# Weft

A *local-first* collaborative text editor. Several people edit the same document at once, offline too, and when they reconnect every replica ends up with exactly the same text: no edit is lost, and text typed at the same time is never interleaved letter by letter.

[![CI](https://github.com/Goti112/weft/actions/workflows/ci.yml/badge.svg)](https://github.com/Goti112/weft/actions/workflows/ci.yml) · [Español](README.es.md)

### [▶ Try the demo](https://goti112.github.io/weft/)

Press **"▶ Escenario guiado"** (guided scenario; the interface is in Spanish): Ana and Bea lose their connection, type in the same place at the same time and, once they are back, all three editors converge. You can also cut the network by hand, add latency, duplicate and reorder messages, and open the inspector. The demo is static: the sync server runs in your browser ([`LocalServer`](apps/web/src/sync/LocalServer.ts)) and speaks the same protocol as the Java server. For the full app, with documents shared between devices, use `docker compose up` (see [Running it](#running-it)).

- **A text CRDT written from scratch:** [Fugue](https://arxiv.org/abs/2305.00583) in TypeScript with no dependencies, checked with property-based tests.
- **A sync server in Java 21 + Spring Boot:** WebSocket, PostgreSQL, incremental catch-up and idempotent retries.
- **A demo that shows the internals:**
  - three live editors, each with a button to cut its network;
  - a network simulator: latency, duplicated and reordered messages;
  - an inspector with every protocol message, the Fugue tree with its tombstones, and the version vectors.

## Architecture

```text
┌───────────────────── Browser (one replica) ───────────────────────┐
│  React + CodeMirror 6                                             │
│      │ edits                      ▲ remote changes (one per batch)│
│  @weft/crdt  FugueDoc ◄──────────► IndexedDB  (one record per op, │
│      │                                         delivery mark)     │
│  SyncClient  (pending queue, mark, backoff, rate limit)           │
└──────┼────────────────────────────────────────────────────────────┘
       │ WebSocket · JSON
┌──────▼──────────── Sync server (Java 21 · Spring) ────────────────┐
│  validate → deduplicate → assign seq → ack → broadcast · catch-up │
│  ops are opaque: the server never interprets or merges text       │
└──────┬────────────────────────────────────────────────────────────┘
       │
   PostgreSQL  ops(doc_id, seq, replica_id, counter, payload jsonb)
```

## Design decisions

**The CRDT lives only in the client.** The server stores and forwards operations without understanding them. The merge logic is in a single place ([`packages/crdt`](packages/crdt)), can be tested in isolation, and the server needs no Java copy of it.

**Fugue instead of RGA.**
- Both converge, but Fugue also guarantees *maximal non-interleaving*. If two people type "hello" and "bye" at the same position, the result is `hellobye` or `byehello`, never `hbelyleo`.
- Each UTF-16 unit is a tree node with a stable id, `(replica, counter)`.
- Deletions leave tombstones, so their ids can still anchor concurrent insertions.
- No edit ever splits a surrogate pair, so emoji survive concurrent editing.

**A causal buffer that doesn't care about arrival order.** If an op is missing its parent (or the character it deletes), it waits, indexed by the id it needs. When that id is integrated, exactly the ops that depended on it wake up. Replaying 10,000 ops in reverse costs the same as in order. See [`FugueDoc.integrate`](packages/crdt/src/FugueDoc.ts).

**Contiguous sequence numbers + a delivery mark.**
- The server gives each stored op a per-document `seq`. Duplicates don't use up a number, so a document's seqs are always exactly `1..head` ([`OpStore`](server/src/main/java/dev/weft/server/store/OpStore.java)).
- The client remembers the largest `n` such that it has received every seq up to `n`. Those that arrive ahead of a gap wait for it to be filled ([`SyncClient`](apps/web/src/sync/SyncClient.ts)).
- On reconnecting, the client sends that mark and the server returns only what is missing. This stays correct even if messages were reordered, duplicated or lost just before a disconnection.

**Idempotent end to end.**
- `(doc, replica, counter)` is unique in PostgreSQL.
- The server acknowledges every op in a batch, including those it already had.
- The CRDT ignores ops it has already applied.

Any message can therefore be retried or delivered twice without harm, and *exactly-once* delivery isn't needed.

**Save before sending.**
- A local edit is written to IndexedDB before it is sent. Reloading the page offline never loses an edit the server hasn't acknowledged yet.
- Each op is its own record: a keystroke costs the same in a 10-character document as in a 100,000-character one ([`IdbStore`](apps/web/src/storage/IdbStore.ts)).
- Tabs share the log under three merge rules:
  - an acknowledged op never becomes pending again;
  - ops that come from the server count as acknowledged;
  - the delivery mark only grows.
- Each tab writes with a new replica id, so two open tabs can never generate the same op id.

**No races between catch-up and live traffic.**
- Within each document, catch-up and the broadcast of new ops run under the same lock.
- `seq` assignment is serialised with a row lock on the document.
- If a client fails in the middle of a broadcast, it is disconnected without holding up delivery to the others.

**Limits designed for a public demo:**
- 500 ops per batch and 64 KiB per message;
- 5 MiB of ops per document;
- 20 messages/s per connection, with a token bucket on both client and server;
- catch-up pages limited by number of ops and by bytes;
- reconnection with exponential backoff and jitter, up to 10 s;
- inactive documents are deleted after 7 days.

## Protocol

| Direction | Message | Contents |
| --- | --- | --- |
| C → S | `hello` | `doc`, `replica`, `lastSeq` (delivery mark) |
| S → C | `catchup` | `ops: [{seq, op}]`, `headSeq`, `done` (paged) |
| C → S | `ops` | `Op[]` |
| S → C | `ack` | `opIds` of the whole batch, duplicates included |
| S → C | `ops` | `[{seq, op}]`, broadcast to the other sessions |
| S → C | `error` | `BAD_MESSAGE` · `NO_HELLO` · `LIMIT_EXCEEDED` · `DOC_NOT_FOUND` |

## Tests

- **Property-based tests** ([fast-check](https://fast-check.dev/)). Each property runs 500 random histories with 2–5 replicas, in which ops arrive out of order, duplicated and half synced. There are three properties:
  - convergence;
  - convergence with emoji and accented characters;
  - no interleaving when typing at the same time.
- **Server integration tests** against a real PostgreSQL with Testcontainers. They cover:
  - deduplication and contiguous `seq`s;
  - 8 threads writing to the same document at once;
  - paged catch-up;
  - malformed messages and every limit.
- **End-to-end tests** with Playwright against the Docker image:
  - two browsers that edit offline and converge;
  - reloading the page with no network;
  - recovering what a closed tab left pending;
  - the demo's guided scenario;
  - a reconnection that resumes from its mark.
- **Performance regression tests.** Catching up on 10,000 ops, in order and in reverse, must take under 2 s, and a keystroke must write only the new op.

CI runs all of them on every push.

### Numbers

Measured with Node 24 on a laptop. Catch-up is for a document typed keystroke by keystroke, with the editor open.

| | |
| --- | ---: |
| Local insertion in the middle of a 100,000-character document | 6 ms |
| Remote op applied in the middle of a 100,000-character document | 0.03 ms |
| Catching up on 10,000 ops with the editor open | 141 ms |
| The same catch-up applied op by op (first version) | ≈ 15 s |

## Running it

```bash
docker compose up --build        # app at http://localhost:8080
```

If port 8080 is taken, set `WEFT_PORT=18081`.

For development you need Node 24, pnpm, Docker and a JDK. The Gradle wrapper downloads JDK 21 if needed.

```bash
pnpm install
pnpm lint && pnpm -r test                     # unit and property-based tests (CRDT + web)
(cd server && ./gradlew test)                 # server tests (needs Docker)
docker compose up -d --build && pnpm --filter e2e test:e2e
```

## Repository layout

```text
packages/crdt   Fugue CRDT: tree, causal buffer, batched application, tests, benchmarks
apps/web        React + Vite + CodeMirror 6: sync client, IndexedDB store, demo, inspector
server          Spring Boot: WebSocket protocol, op store, limits, cleanup
e2e             Playwright tests against the Docker image
```

## Next steps

- Several server instances coordinated through Redis pub/sub, with k6 load tests.
- Other users' cursors and selections.
- Tombstone compaction.
- An order-statistic tree for O(log n) local edits.

## License

[MIT](LICENSE) © 2026 Miquel Manzano

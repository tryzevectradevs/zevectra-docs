# Simulation state recovery

The core now exports validated versioned snapshots, recomputes locked and consumed amounts on restore, and expires stale reservations. The API optionally saves snapshots to a local JSON file. Set ZEVECTRA_STATE_FILE to an existing private directory's file path. This remains a single-process simulation, without database locking, multi-user isolation or on-chain custody.

For reservation retries, generate a unique Idempotency-Key per logical request and keep the same amount, pool and TTL. The SDK accepts reserve(input, {idempotencyKey}). Reuse the key only for that operation. A conflict returns HTTP 409. A persistence failure returns 503.

Tests cover restart recovery, duplicate request handling and accounting conservation. Solidity fuzz tests exercise accounting, expiry and terminal-state protection; they do not constitute an audit.

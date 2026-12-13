# Architecture

```mermaid
flowchart LR
  User --> SDK
  Agent --> MCP
  MCP --> SDK
  SDK --> API
  API --> Core
  Ledger[CapacityLedger prototype] --> Indexer
```

Core runs an in-memory state machine. API exposes it over HTTP; SDK wraps the API; MCP exposes read-only tools by default and optional simulated mutations. The EVM ledger is a separate experiment, not connected to the simulation. Indexer reads ledger events from a configured RPC. No token contract integration or custody exists.

## State model
Reserved transitions to released, settled, or expired. Each terminal state is irreversible. Amounts are integer base units, never floating point. Capacity = available + locked + consumed. Settlement consumes accounting capacity; release/expiry restores it. Core expires on access; Solidity requires an explicit expire call. Neither proves actual backing.

## Repositories
[Core](https://github.com/tryzevectradevs/zevectra-core) · [API](https://github.com/tryzevectradevs/zevectra-api) · [SDK](https://github.com/tryzevectradevs/zevectra-sdk) · [MCP](https://github.com/tryzevectradevs/zevectra-mcp) · [Contracts](https://github.com/tryzevectradevs/zevectra-contracts) · [Indexer](https://github.com/tryzevectradevs/zevectra-indexer) · [Examples](https://github.com/tryzevectradevs/zevectra-examples).

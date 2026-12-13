# On-chain read infrastructure

Phase 3 adds the EVM read adapter to zevectra-indexer. Kinetiq Elysium uses chain ID 99901 and native HYPE. References: https://blog.arbitrum.io/elysium-joins-the-programmable-economy/ and https://elys.run/docs. Do not confuse it with other networks named Elysium.

## Prerequisites
Independently verified RPC, an explicitly approved CapacityLedger deployment, its verified runtime code hash (Keccak-256), and a confirmation policy. No deployment or official ledger address is supplied by this release. Do not use the ZEV token address as a ledger address.

Set RPC_URL, CHAIN_ID, LEDGER_ADDRESS, LEDGER_CODE_HASH and CONFIRMATIONS. Read a pool or reservation using the indexer read CLI. Reads share a confirmed block number, verify chain and runtime identity, and reject a changed block hash. This is not an L1 finality proof.

## Event reconciliation
Collect a complete, ordered event history from the verified ledger's deployment block. The indexer replay library checks pool creation, capacity bounds, duplicate logs, event ordering and valid finalization. The reconcile CLI compares one pool with contract accounting at the last event block. Matching values do not establish complete history, collateral or economic solvency.

## AI tools
MCP exposes two opt-in, read-only chain tools. Enable only with verified configuration. Simulated mutation tools remain separate; no blockchain signing tools or private keys are required.

## Status
Unit tests use a mocked RPC client. Actual Elysium RPC behavior and a deployed contract still need verification. Production operation requires persistent checkpoints, reorg handling, monitoring and security review.

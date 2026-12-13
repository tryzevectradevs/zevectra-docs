# Security boundaries

No production deployment, audit, escrow, real asset settlement, wallet signing, or guarantees of financial backing are included.

Simulation state is shared, volatile and single process; API auth is a single optional bearer token, not user-level authorization. Keep it local. Do not expose publicly without TLS, authentication, rate limits, tenant isolation, storage and monitoring. Use dedicated test credentials. MCP tools do not handle private keys. Never place secrets in repository files.

The prototype ledger has one immutable operator and no funds custody. Operator-declared capacity can be inaccurate; it is not proof of liquidity. Expired commitments require explicit cleanup. Review access control, invariants, liveness and upgrade strategy before deploying anything. Use independent security review and property/fuzz testing.

Indexer reads configured addresses only. Verify the RPC chain ID, bytecode, deployment source, finality and reorg strategy. RPC events alone do not prove collateral.

Report issues privately to the maintainer through the project's official contact channels; never include private keys or real user data.

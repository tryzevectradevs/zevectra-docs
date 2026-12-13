# Readiness roadmap

## Preview
- Deterministic simulation engine and lifecycle tests.
- Local HTTP API and typed client.
- Stdio MCP integration with read-only defaults.
- EVM accounting prototype and bounded event reader.
- End-to-end local examples.

## Before testnet
Verify CI results, improve invariant/fuzz coverage, test real RPC compatibility, confirm network configuration, and document threat model. Obtain deployment approval.

## Before production
Define collateral and settlement semantics, persistence, authentication, quotas, finality and reconciliation. Independent audit and operational security review. Publish verifiable deployed addresses only after deployment.

Token availability does not establish infrastructure readiness. Track progress with verified commits and test/deployment results, not feature claims.

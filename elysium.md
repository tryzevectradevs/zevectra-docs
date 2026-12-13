# Elysium integration checklist

The intended ecosystem is Elysium. Contract implementation is EVM-compatible Solidity. Keep deployment configuration external until verified against authoritative network documentation.

1. Verify canonical RPC, chain ID, gas token, explorer, testnet availability and finality assumptions.
2. Confirm wallet and deployer access on the intended test environment.
3. Run local Foundry tests and independent review; deploy only with explicit approval and a test account.
4. Record verified contract address, bytecode, compiler settings, deployment transaction and network.
5. Configure the read-only indexer with the verified ledger address and a bounded block range.
6. Implement an explicit production API adapter only after the on-chain model, custody and security requirements are approved.

The ZEV token contract address is not the CapacityLedger address. Never use one in place of the other. No network deployment is included in this repository.

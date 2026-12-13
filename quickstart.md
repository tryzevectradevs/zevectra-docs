# Local quickstart

Install Node.js 22+ and Git. Clone https://github.com/tryzevectradevs/zevectra-api, run npm install, npm test, npm start. API listens on 127.0.0.1:8787.

```sh
curl http://127.0.0.1:8787/health
curl http://127.0.0.1:8787/v1/pools/demo
curl -X POST http://127.0.0.1:8787/v1/quote -H 'Content-Type: application/json' -d '{"poolId":"demo","amount":"100","ttl":60}'
```

Clone zevectra-examples and run npm install, npm test, npm start. For MCP, clone zevectra-mcp, install, and set the local desktop client's stdio configuration to the sample configuration. API must be running. Set a token if required; do not put credentials in Git. Mutating tools are disabled by default. Install Foundry separately for contracts and run forge test.

Every result from the local API is simulated. No public hosted API or deployed ledger is implied.

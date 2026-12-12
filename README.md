# Qevane benchmarks

Reproducible bounded HTTP latency and throughput measurements against Qevane API.

Part of [Qevane Engineering](https://github.com/tryqevanedevs), targeting [@Enter_Elysium](https://x.com/Enter_Elysium).

## Run locally

```sh
npm test
node src/benchmark.js http://127.0.0.1:8787 100 4
```

## Boundaries

Only loopback HTTP targets accepted by this baseline. Explicit sample and concurrency bounds. No benchmark results are prepopulated. Synthetic fixtures do not establish real network performance.

[Design notes](docs/ARCHITECTURE.md) · [Security](SECURITY.md)

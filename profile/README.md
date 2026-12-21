# Tbench AI

Open-source security tooling, multi-agent coding handoff benchmarks, and verifiable Docker evaluation suites.

We publish reproducible, zero-dependency Python tooling under Apache-2.0 while keeping held-out benchmark suites isolated behind maintainer-approved Docker verifiers (`--network none`), following the public-reference / private-verifier model popularized by Terminal-Bench.

## Open-Source Repositories

| Repository | What it does | Install | Live Surface |
| --- | --- | --- | --- |
| [`Tbench-AI/redbox`](https://github.com/Tbench-AI/redbox) | Stdio MCP security firewall, `redbox.lock` SHA-256 tool-definition lockfile, static/SARIF scanner (`RB001`-`RB010`), and 8-vector OWASP ASI / SAFE-MCP benchmark harness. Zero runtime dependencies. | `pip install git+https://github.com/Tbench-AI/redbox.git` | [redbox.tbench.in](https://redbox.tbench.in) |
| [`Tbench-AI/relaybench`](https://github.com/Tbench-AI/relaybench) | Multi-agent coding handoff benchmark, `HANDOFF.md` linter/scorer, compute-budget model router across 45 closed & open-weight models, and MAGRPO rollout gym. Zero runtime dependencies. | `pip install git+https://github.com/Tbench-AI/relaybench.git` | [relay.tbench.in](https://relay.tbench.in) |

## Quickstart

Try the MCP firewall against a local adversarial server with zero API keys or network calls:

```bash
pip install git+https://github.com/Tbench-AI/redbox.git
redbox proxy --demo
redbox bench --controls
```

Run local `HANDOFF.md` scoring, route a multi-stage coding cascade across open-weight and frontier models, or validate the 3 public reference suites:

```bash
pip install git+https://github.com/Tbench-AI/relaybench.git
tbench-relay suites
tbench-relay route --budget 2.50 --open-weights-only
```

## Contributing & Verifier CI

- Both repositories accept pull requests for new MCP detection rules, Streamable HTTP / SSE transports, CLI harness adapters, and public reference tasks.
- Public unit tests and wheel smoke checks run automatically on Ubuntu and Windows for every pull request.
- Held-out verification runs require a maintainer `/run-verifier` comment backed by a protected GitHub Environment (`verifier-secrets`), so contributors can test cleanly against public suites without exposing private grading keys or held-out tasks.

## Links

- Platform & Engineering Blog: [tbench.in](https://tbench.in) · [tbench.in/blog](https://tbench.in/blog)
- MCP Security Benchmark: [redbox.tbench.in](https://redbox.tbench.in)
- Multi-Agent Handoff Leaderboard: [relay.tbench.in](https://relay.tbench.in)
- Open-Weight RL Environments: [synth.tbench.in](https://synth.tbench.in)
- X: [@tbench_ai](https://x.com/tbench_ai)

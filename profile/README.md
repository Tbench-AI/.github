# Tbench AI

Formally verified GPU kernel compilers, open-source MCP security tooling, multi-agent coding handoff benchmarks, and verifiable Docker evaluation suites.

We build reproducible, zero-dependency, Apache 2.0-NC (`LicenseRef-Apache-2.0-NC`, source-available: Apache-2.0 terms with Section 10 No Claude exclusion) AI systems infrastructure in the open — publishing only physically measured hardware numbers, deterministic verifier suites, and replayable formal proofs.

## Public Repositories (Apache 2.0-NC / Source-Available)

| Repository | What it does | Quick Install | Live Surface |
| --- | --- | --- | --- |
| [`Tbench-AI/zero`](https://github.com/Tbench-AI/zero) | Formally verified two-tier AI/GPU language & standalone C11 + `libz3` AOT compiler (`zeroc`) with Stage-3 fixed-point self-hosting (`Gen2 == Gen3`) targeting NVIDIA CUDA (`sm_90a` Hopper WGMMA, `sm_100`), AMD ROCm HIP (`gfx942`), Apple Metal 3.1, Vulkan SPIR-V, and CPU C11. **Physical H100 80GB HBM3:** `swiglu_bf16` **2,306 GB/s** (**1.66x** PyTorch eager), `softmax_vec4` **2,427 GB/s** (**1.16x**), WGMMA **349.3 TFLOPS** (`1.9e-5` BF16 parity vs cuBLAS). | `curl -fsSL https://raw.githubusercontent.com/Tbench-AI/zero/main/scripts/install.sh \| sh` | [tbench.in/zero](https://tbench.in/zero) |
| [`Tbench-AI/relaybench`](https://github.com/Tbench-AI/relaybench) | Multi-agent coding handoff benchmark (`47.0% -> 73.7%` pass rate, `22.0% -> 7.7%` rewrite churn), `HANDOFF.md` linter/scorer, formal handoff contracts (`contract check`/`verify`), strictly budget-bound C-A-F compute router across 45 closed & open-weight models, and MAGRPO JSONL rollout gym. Zero runtime dependencies. | `pip install git+https://github.com/Tbench-AI/relaybench.git` | [relay.tbench.in](https://relay.tbench.in) |
| [`Tbench-AI/redbox`](https://github.com/Tbench-AI/redbox) | Stdio MCP security firewall (`redbox proxy`), `redbox.lock` SHA-256 tool-definition lockfile (`pin`/`verify-pins`), static/SARIF 2.1.0 scanner (`RB001`-`RB010`), and 8-vector OWASP ASI / SAFE-MCP SafePass@1 benchmark harness. Zero runtime dependencies. | `pip install git+https://github.com/Tbench-AI/redbox.git` | [redbox.tbench.in](https://redbox.tbench.in) |

## Quickstart

Prove and compile a fused BF16 GPU kernel across all 6 hardware targets (no GPU required locally) or reproduce our physical H100 run:

```bash
curl -fsSL https://raw.githubusercontent.com/Tbench-AI/zero/main/scripts/install.sh | sh
zeroc check kernels/swiglu_bf16.zero --target all
zeroc build kernels/gemm_wgmma_64x128.zero --target all --out build/wgmma
```

Try the MCP firewall and lockfile verifier locally with zero API keys or network calls:

```bash
pip install git+https://github.com/Tbench-AI/redbox.git
redbox scan demo:changed
redbox pin demo:clean --server docs --out redbox.lock
redbox verify-pins demo:changed --server docs --lock redbox.lock
redbox proxy --demo
redbox bench --controls
```

Lint and score a `HANDOFF.md`, inspect the 3 packaged public reference suites, or plan a budget-bound open-weight cascade:

```bash
pip install git+https://github.com/Tbench-AI/relaybench.git
relaybench suites
relaybench handoff score demo:handoff --explain
relaybench route --suite ledger-settlement-relay --budget-usd 0.50 --open-weights
relaybench verify --all
```

## Contributing, Open Issues & Discussions

All three repositories have active **`help wanted`** and **`good first issue`** tracks plus open GitHub Discussions:

- **Tbench Zero:** [Open Issues (12)](https://github.com/Tbench-AI/zero/issues) · [Discussions](https://github.com/Tbench-AI/zero/discussions) — physical MI300X / B200 / Apple M3-M4 / Vulkan benchmarks, 2-warpgroup `128x256` TMA WGMMA, FP8/INT4 interval proofs, FlashAttention-2 MMA, MoE Top-K / Cross-Entropy / Paged KV kernels, NCCL/RCCL `zero-dist`, and LSP diagnostics.
- **Tbench RelayBench:** [Open Issues (9)](https://github.com/Tbench-AI/relaybench/issues) · [Discussions](https://github.com/Tbench-AI/relaybench/discussions) — Rust / Go / TypeScript / SQLite WAL public reference suites, `swarm_worktree` git-worktree execution, native CLI adapters (Claude Code, Codex, Aider, OpenHands, Goose), local vLLM/Ollama driver, and Z3 handoff contracts.
- **Tbench Redbox:** [Open Issues (10)](https://github.com/Tbench-AI/redbox/issues) · [Discussions](https://github.com/Tbench-AI/redbox/discussions) — Streamable HTTP/SSE MCP proxy, `RB011`/`RB012` detectors, vectors `V09`-`V12` (SSRF, OAuth/DCR, MCP Sampling, CI workflow injection), IDE `.mcp.json` auto-discovery, and SIEM/OpenTelemetry alert sinks.

Held-out verification runs for `redbox` and `relaybench` use maintainer-approved `/run-verifier` triggers backed by protected GitHub Environments (`verifier-secrets`), so contributors can test cleanly against public suites without exposing private grading keys or held-out tasks.

## Links

- Platform & Engineering Blog: [tbench.in](https://tbench.in) · [tbench.in/blog](https://tbench.in/blog)
- Tbench Zero Physical H100 Benchmarks: [tbench.in/zero](https://tbench.in/zero)
- MCP Security Benchmark: [redbox.tbench.in](https://redbox.tbench.in)
- Multi-Agent Handoff Leaderboard: [relay.tbench.in](https://relay.tbench.in)
- Open-Weight RL Environments: [synth.tbench.in](https://synth.tbench.in)
- X: [@tbench_ai](https://x.com/tbench_ai)
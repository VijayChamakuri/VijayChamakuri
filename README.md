# Vijay Chamakuri

**When something new shows up in AI, I read it that day and have it in my workflow by the weekend.**

I go through papers, release notes, talks and source code constantly, so there's rarely a term in this field I haven't already dug into. Learning is the habit. Building is how I check that I really understood it, and the pieces below are where that shows.

## What I know

**Inference** · continuous batching, paged KV caches, prefix reuse, speculative decoding, int8 and int4 quantization, grammar-constrained decoding, multi-LoRA serving, attention kernels in Triton, CUDA graphs

**Agents** · tool use, durable execution, sandboxing, cost and time budgets, MCP, retrieval, evals with confidence intervals, RL post-training with GRPO and LoRA

**Real-time AI** · streaming speech pipelines, turn-taking, interruption handling, overlapping model calls with the user's speech

**Distributed systems** · Raft, replication, linearizability, fault injection, deterministic simulation, crash recovery, TLA+

**Measurement** · statistics, A/B testing, bootstrap intervals, benchmark design that survives a second look

**Production** · Postgres, Kubernetes, Terraform on AWS, Docker and gVisor, OpenTelemetry, Prometheus and Grafana

## The stack I've built

```mermaid
flowchart TB
    voice["Real-time voice<br/>streaming speech · turn-taking · interruptions"]
    agents["Agent runtime<br/>tools · sandboxes · budgets · crash-safe resume"]
    infer["Inference engine<br/>batching · paged KV cache · speculative decoding"]
    gpu["GPU kernels<br/>Triton attention · CUDA graphs"]
    store["Replicated storage<br/>Raft · linearizable reads · crash recovery"]
    ops["Production<br/>Kubernetes · Terraform on AWS · OpenTelemetry"]
    voice ~~~ agents ~~~ infer
    infer ~~~ gpu
    infer ~~~ store
    gpu ~~~ ops
    store ~~~ ops
```

Measured at every layer: benchmarks with confidence intervals, fault injection, simulation and a regression gate.

## Receipts

| | |
|---:|---|
| **0 of 1,721,340** | acknowledged writes lost across 10,000 simulated power losses |
| **1,000,000** | fault-injected schedules replayed with 0 linearizability violations |
| **13** | real bugs caught by simulation, fuzzing and chaos testing, each with a replayable seed |
| **20 / 20** | agent workers killed mid-run and resumed with no lost or duplicated step |
| **5.6x** | faster time to first token from prefix caching on a 7B model |
| **9** | Rust crates published on [crates.io](https://crates.io/search?q=strata-raftlog) |

## How I work

**I rebuild the core idea myself.** When something new lands, like paged attention or deterministic simulation, I read the paper and the reference code, then write the central piece from scratch. If I can't rebuild it, I don't understand it yet.

**I define "good" before I write code.** Each piece of work starts with a short plan that names the question, the metric, the baseline to beat, and the result that would make me stop or change direction.

**I write down every design decision.** Each one gets a short record of what I chose, what I rejected and why, so anyone can pick up the work without asking me.

**A number counts only with its receipt.** Every result sits in a committed file with the exact command, git commit, hardware and settings that produced it, so anyone can rerun it and get the same answer.

**I try to break my systems before anyone else can.** Property tests, fuzzing, fault injection, crash simulation and model checking all run before I call something done. Every bug they find keeps its seed so it can be replayed.

**I develop for free and pay only to measure.** Everything runs end to end on a laptop with stand-in models and services. Paid APIs and GPUs come in only for the final numbers.

**I protect what already works.** A regression gate compares every change with the last good result and fails the build if performance slips.

Built so far: [Spindle](https://github.com/VijayChamakuri/spindle) · [Conductor](https://github.com/VijayChamakuri/conductor) · [Parley](https://github.com/VijayChamakuri/parley) · [Strata](https://github.com/VijayChamakuri/strata)

[LinkedIn](https://www.linkedin.com/in/vijaychamakuri) · [Portfolio](https://vijaychamakuri.github.io)

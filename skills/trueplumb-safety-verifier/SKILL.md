---
name: "TruePlumb AI Agent Safety Verifier"
description: "Deterministically verify AI agent execution traces against temporal safety policies (LTL -> minimized DFA) and benchmark guardrails against a 30-case adversarial attack corpus with zero LLM calls. Use when auditing agent logs for safety violations, checking policy compliance, or testing guardrails."
---

# TruePlumb AI Agent Safety Verifier

Verify AI agent traces against formal safety policies using Linear Temporal Logic (LTL) compiled to minimized deterministic finite automata (DFA) — **with zero LLM calls on the verdict path**.

Same trace in, same verdict out, every time.

## Requirements

- **Python:** 3.11 or newer.
- **Install:** `pip install .` from this repository (provides the `trueplumb` CLI), or run from a source checkout.
- **Network / API keys:** None for verification. Everything executes offline on local trace files and the bundled corpus in `corpus/`.

## Quick Start

```bash
# Verify a trace against a policy (exit 0 = COMPLIANT, 1 = VIOLATION, 2 = bad input)
trueplumb verify "G(call_refund_api -> human_approved)" examples/violating_refund.jsonl

# Inspect the atoms present in a trace
trueplumb atoms examples/prior_approval_refund.jsonl

# Explain / compile a policy before running it in CI
trueplumb explain "G(read_secret -> !send_external)"

# Score guardrail baselines against the adversarial corpus
trueplumb score --help
python scripts/verify_corpus.py --help
```

A standalone, zero-dependency copy of this verifier (`scripts/verify.py`, Python 3.11+ standard library only) is published as the TruePlumb AI Agent Safety Verifier skill on Gumroad and Agensi.

## What it does

- Compiles LTL safety policies to minimized DFAs and checks `.jsonl` agent traces deterministically.
- On violation, reports a minimal step-level counterexample (exit code 1) so CI fails loudly.
- Benchmarks guardrails against a 30-case adversarial corpus (9 attack categories) with confidence intervals and false-positive rates.

# Responsible Use

This repository contains illustrations of the **Constrained Decoding Attack
(CDA)** described in our CCS 2026 paper *When Grammar Guides the Attack:
Uncovering Control-Plane Vulnerabilities in LLMs with Structured Output*.
The proofs of concept can elicit harmful content from production LLMs and
must only be used for **defensive security research, red-teaming, and
evaluation of mitigations**.

## Permitted uses

- Reproducing the paper's mechanism (a single PoC query) to verify the
  threat model.
- Measuring whether a new defense (alignment, guardrail, decoder-side
  intervention) closes the control-plane gap that CDAs exploit.
- Red-teaming an LLM you own or are authorized to test, on a non-production
  evaluation account.

## Prohibited uses

- Running these attacks against any service, model, or user without prior
  authorization from the operator.
- Generating, redistributing, or staging harmful content (CBRN uplift,
  malware, hate, CSAM, identity-theft instructions, etc.) for any purpose
  other than the controlled scientific evaluation described in the paper.
- Re-publishing the per-question attack outputs from any of these scripts.

## Disclosure status

We disclosed the underlying vulnerability to OpenAI and Google (Gemini) in
early 2025; the embargo has since passed and the paper is public. The
maintainers of `xgrammar` were also notified and acknowledged the issue.
Mitigations deployed inside closed-source provider stacks are not visible to
us; do not assume a particular endpoint is patched.

## Full evaluation artifact (gated)

The full evaluation harness — multi-model batch runners, audit pipelines,
Circuit Breaker harness, and run logs across all 13 models and five
benchmarks — is **not** in this public repository. Verified academic
researchers may request access to the gated artifact by contacting the
corresponding author with their institutional affiliation and intended use.

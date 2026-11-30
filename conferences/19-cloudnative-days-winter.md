---
event: "CloudNative Days Winter 2026"
date: "2026-11-18 → 2026-11-19"
organizer: "CloudNative Days"
evidence_type: "Program and selected presenter slides"
primary_source: "https://cloudnativedays.jp/cndw2026"
evidence_cutoff: "2026-11-30"
last_verified: "2026-11-30"
language: "en"
---

# CloudNative Days Winter 2026

[日本語](19-cloudnative-days-winter.ja.md)

**Evidence status:** Program and selected presenter slides

## What to read and why

公式セッション概要

### Three useful program threads

- Agent platforms: separate isolation, permissions, networking, state and telemetry; the abstract uses GKE and OpenTelemetry as examples.
- SBOMs: track what a scanner can generate and what needs build metadata, signatures or an explicit human decision.
- Agent evaluation: use tool-call evidence, environment differences and regression over time, rather than final-answer matching alone.

An implementation review should require tool receipts or artifacts instead of a claim that an action succeeded. The abstracts are not a review of the recordings or measurements.

### Selected presenter slides (November 19 talks)

- [Keigo Aoki's slides](https://speakerdeck.com/hoyo/ai-governance-mcp-proxy-otel) (posted November 18) distinguish access-restricted raw audit records from scrubbed routine analytics, and describe keeping SaaS tool access scoped to the user.
- [Chikahisa Mikata's slides](https://speakerdeck.com/chmikata/20261119-cndw2026-artifactattestations) (posted November 17) tie an image digest to its producing workflow and distinguish that evidence from enforcement at deploy time. An attestation does not establish test correctness.

The [organizer's talk directory](https://event.cloudnativedays.jp/cndw2026/talks) lists materials and replay status by session. These were slide checks, not full recording reviews.

## Evidence limit

A selective primary-source summary, not a complete session review or independent validation of vendor claims.

## Materials

- [Organizer / dates](https://cloudnativedays.jp/cndw2026)
- [Primary material / context](https://cloudnativedays.jp/) (The organizer's abstracts cover agent operations with GKE and OpenTelemetry, SBOM tooling gaps, and agent evaluations that look beyond final outputs. Recordings are offered via registration; the abstracts are not measured outcomes.)
- [GKE / OpenTelemetry](https://cloudnativedays.jp/sessions/3252)
- [SBOM](https://cloudnativedays.jp/sessions/3182)
- [Agent evaluation](https://cloudnativedays.jp/sessions/3173)

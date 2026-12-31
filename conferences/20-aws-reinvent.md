---
event: "AWS re:Invent 2026"
date: "2026-11-30 → 2026-12-04"
organizer: "Amazon / AWS"
evidence_type: "Organizer preview and selected December product announcements"
primary_source: "https://aws.amazon.com/events/reinvent/faqs/"
evidence_cutoff: "2026-12-31"
last_verified: "2026-12-31 (JST)"
language: "en"
---

# AWS re:Invent 2026

[日本語](20-aws-reinvent.ja.md)

**Evidence status:** Selected vendor announcements; no recordings reviewed

## What to read and why

AWS folded re:Inforce into re:Invent this year; November 29 online previews do not change the main event dates. The November 30 preview has now been supplemented by selected primary-source December announcements.

## Security announcements confirmed

- December 1: AWS announced additional Continuum capabilities for code supply chains (preview), threat investigation and previously approved containment (gated preview), and agent discovery (gated preview). AWS Assurance was announced as generally available. The announcement distinguishes tested fixes delivered for review from automatically trusted model output. [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-is-making-a-higher-standard-of-security-possible/).
- December 4: AWS described its agent and workload identity preview. A workload-specific identifier is included in AWS IAM sessions; attestation precedes the issuance of temporary credentials, and CloudTrail records the identifier. The preview covers EKS and selected AgentCore environments; non-AWS services may use short-lived JWT or X.509 credentials. [AWS Security Blog](https://aws.amazon.com/blogs/security/aws-iam-now-gives-each-ai-agent-and-workload-its-own-identity-preview/).

## Repository interpretation

Use independently verified identities rather than shared long-lived secrets; check scope, audit attribution and revocation. Keep autonomous containment inside pre-approved, reversible boundaries, and compare preview status and actual availability before production adoption.

## Evidence limit

The dated AWS announcements were reviewed on December 31 JST. They are vendor claims about releases and previews, not independent tests, customer outcomes or confirmation of any entire keynote. Recordings are not reviewed.

## Materials

- [Organizer / dates](https://aws.amazon.com/events/reinvent/faqs/)
- [Primary material / context](https://aws.amazon.com/events/reinvent/livestream/)
- [re:Inforce integration](https://aws.amazon.com/events/reinforce)
- [Security, identity and governance guide (2026-11-21)](https://aws.amazon.com/jp/blogs/news/your-aws-security-identity-and-governance-guide-to-reinvent-2026/)

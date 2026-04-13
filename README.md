# TrustSignal Public Review

> Status: `secondary` `public-review`
>
> This repo is a sanitized public review package.
>
> The primary live public docs source is `v0-signal-new`.

## Source of Truth

Canonical repo roles and ownership are defined in [TrustSignal/docs/REPO_ROLES.md](https://github.com/TrustSignal-dev/TrustSignal/blob/master/docs/REPO_ROLES.md).

TrustSignal is evidence integrity infrastructure for high-trust workflows.

It sits behind an existing intake or compliance process, generates signed
cryptographic receipts at ingestion, and gives teams a way to prove that a
record has not changed after collection.

## What TrustSignal does

- Adds evidence integrity without forcing workflow replacement
- Supports lightweight pilot adoption through minimal integration
- Uses signed receipts and verification flows to detect drift or tampering
- Focuses on high-stakes records, compliance evidence, and trust-sensitive data paths

## Public review overview

This repository is intentionally limited to public-facing review material.

It is appropriate for:

- product positioning
- sanitized technical summaries
- pilot request context
- public legal, privacy, and security language

It is not intended to expose:

- production source code
- internal architecture detail beyond high-level summaries
- registry adapters or private integrations
- credentials, secrets, or infrastructure configuration
- private datasets, test fixtures, or operational workflows

## Website narrative

TrustSignal is presented publicly as evidence integrity infrastructure without
workflow changes.

The public story centers on:

- the problem of post-collection drift and fraud
- mathematical proof rather than process-only controls
- near-zero workflow disruption
- a lightweight pilot path for early adopters

## Pilot inquiries

Pilot and integration inquiries should be routed through the TrustSignal
website or by email to info@trustsignal.dev.

## Rights

All materials in this repository are proprietary unless TrustSignal states
otherwise in writing. See [LICENSE.md](./LICENSE.md).

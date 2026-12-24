# Workflow

Workflow runs human approvals for independent applications: versioned routes, cases, assignments, delegation, quorum, decisions, history and qualified outcomes. It establishes whether a required procedure has been fulfilled; the requesting application keeps authority over the action itself.

**Status:** this repository contains the public contract and declarations only, with no implementation or release.

## Capabilities

- Single, parallel, conditional and waiting approval stages, with veto, separation of duties and escalation.
- Standalone review requests and approvals bound to an exact source action and subject revision.
- Server service, protected HTTP interface, typed client, events and test substitute.
- Optional accessible Approvals workspace.

## Install and integrate

The intended package is `@nuxt-layers/workflow`; it cannot yet be installed. A host composes it once with `createWorkflow`, passing an application PostgreSQL pool, its identity, access, time, configuration, cryptographic, audit and privacy providers, and a binding for each source whose actions need approval. See [Install](CONTRACT.md#install) and [Host passes](CONTRACT.md#host-passes).

Required and optional dependencies are listed under [provider bindings](CONTRACT.md#provider-bindings). Consumers can build against the contract before an implementation exists.

## Documents

| Document | Purpose |
|---|---|
| [Public contract](CONTRACT.md) | Everything needed to implement, consume or substitute Workflow |
| [Capability declaration](capability.json) | Provided and required capabilities |
| [Infrastructure requirements](infrastructure-requirements.json) | What the hosting environment must supply |
| [Toolchain](toolchain.json) | Development versions |
| [Resources](RESOURCES.md) | Governing records and references |
| [Contributing](CONTRIBUTING.md), [agent instructions](AGENTS.md) | How to work in this repository |
| [Changelog](CHANGELOG.md) | Notable changes |

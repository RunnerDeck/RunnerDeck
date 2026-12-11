# RunnerDeck documentation

![RunnerDeck — self-hosted GitHub Actions runner management](https://raw.githubusercontent.com/RunnerDeck/.github/225d0e4844f31246ed7d35c2d6bd4b33d9a5360f/profile/assets/runnerdeck-banner.png)

**Branding:** v1.7 RC1 (preview). Public branding remains v1.6; visual acceptance pending.

**Status:** in development. This repository is a public product information repository, not a released desktop application or public source-code distribution.

[Product overview](../README.md) · [Organization Hub RC1](https://github.com/RunnerDeck/.github/tree/branding/v1.7-neon-evolution)

## Documentation resources

<p align="center"><img src="https://raw.githubusercontent.com/RunnerDeck/.github/5d7450bfc48041417368005139f7758ff4bce67c/profile/assets/neon-v1.7/org07/headers/documentation.svg" alt="Documentation resources — Roadmap, architecture and release readiness" width="100%" /></p>

<p align="center">
  <a href="ROADMAP.md"><img src="https://raw.githubusercontent.com/RunnerDeck/.github/7c2cd67d4297eb47c56ca5748534ad7432d1958d/profile/assets/neon-v1.7/org07/cards/roadmap.svg" alt="Development roadmap — Planned milestones" width="48%" /></a>
  <a href="ARCHITECTURE.md"><img src="https://raw.githubusercontent.com/RunnerDeck/.github/5d7450bfc48041417368005139f7758ff4bce67c/profile/assets/neon-v1.7/org07/cards/architecture.svg" alt="Technical Direction — Proposed desktop architecture" width="48%" /></a>
</p>

<p align="center">
  <a href="RELEASE-READINESS.md"><img src="https://raw.githubusercontent.com/RunnerDeck/.github/5d7450bfc48041417368005139f7758ff4bce67c/profile/assets/neon-v1.7/org07/cards/release.svg" alt="Release Readiness — Required acceptance gates" width="48%" /></a>
  <a href="https://github.com/RunnerDeck/.github/tree/branding/v1.7-neon-evolution"><img src="https://raw.githubusercontent.com/RunnerDeck/.github/7c2cd67d4297eb47c56ca5748534ad7432d1958d/profile/assets/neon-v1.7/org07/cards/hub.svg" alt="Organization Hub — Governance and community" width="48%" /></a>
</p>

| Document | Scope |
| --- | --- |
| [Roadmap](ROADMAP.md) | Planned delivery stages and acceptance gates |
| [Technical direction](ARCHITECTURE.md) | Proposed architecture; not implemented modules |
| [Release readiness](RELEASE-READINESS.md) | Evidence required before a public release |
| [License](../LICENSE) | Existing proprietary freeware license |
| [Organization handbook](https://github.com/RunnerDeck/.github/tree/branding/v1.7-neon-evolution/organization) | Shared governance and engineering standards |
| [Design system](https://github.com/RunnerDeck/.github/tree/branding/v1.7-neon-evolution/design-system) | Brand tokens and component reference |
| [Support](https://github.com/RunnerDeck/.github/blob/main/SUPPORT.md) | Non-sensitive feedback and official resources |

## What is RunnerDeck?

RunnerDeck aims to make managing GitHub Actions self-hosted runners easier through a unified, user-friendly interface. It is designed for individual developers, home labs, development teams and, in the future, more advanced infrastructure environments.

Rather than replacing GitHub Actions, RunnerDeck is intended to complement it by bringing runner administration, workflow visibility, system monitoring, diagnostics and planned remote control together in one place.

## Platform editions

| Edition | Status | Purpose |
| --- | --- | --- |
| RunnerDeck Desktop — Windows | In development | Graphical runner administration, monitoring and diagnostics on Windows. |
| RunnerDeck Desktop — Linux | In development | Graphical runner administration and platform-specific integration on Linux. |
| RunnerDeck Server (Experimental) | Future concept — paused | Potential centralized, headless and remote management of runners across multiple machines. |
| RunnerDeck Hybrid (Experimental) | Future concept — paused | Potential combination of desktop and centralized server management. |

The desktop editions are the current development focus. Server and Hybrid are experimental future directions, not available editions or commitments to a release date.

## Intended capabilities

| Area | Project goals |
| --- | --- |
| Runner management | Configure, organize and monitor self-hosted runners and their lifecycle. |
| GitHub integration | View connected repositories, GitHub Actions workflows and runner information. |
| Workflow monitoring | Inspect workflow runs, job status, results and execution logs. |
| System monitoring | Monitor host resources, including CPU, memory and storage. |
| Standard diagnostics | Analyze logs, identify common issues and support troubleshooting. |
| AI-assisted diagnostics | Explore optional local and online AI-assisted analysis, with user-controlled configuration. |
| Security and credentials | Support secure credential handling, permissions and privacy-conscious operation. |
| Notifications | Provide configurable status updates, warnings and alerts. |
| Settings and usability | Support customizable preferences and an accessible management experience. |
| Remote control | Explore secure, permission-based remote monitoring and control of authorized runner hosts, including runner lifecycle actions and remote diagnostics. |
| Multi-machine management | Explore centralized runner administration through future experimental Server and Hybrid concepts. |

These are intended capabilities. Individual features may be incomplete, unavailable or subject to change until verified and documented in a public release.

## Documentation and resources

| Resource | Purpose |
| --- | --- |
| [Documentation index](README.md) | Product information and shared standards |
| [Development roadmap](ROADMAP.md) | Planned milestones and validation gates |
| [Technical direction](ARCHITECTURE.md) | Proposed desktop architecture and security boundaries |
| [Release readiness](RELEASE-READINESS.md) | Evidence required before publishing a build |
| [Organization handbook](https://github.com/RunnerDeck/.github/tree/branding/v1.7-neon-evolution/organization) | Governance and repository standards |

## Availability and feedback

This public repository introduces RunnerDeck and its development direction. This README is not an announcement of a downloadable or production-ready build.

Availability, installation requirements and supported platforms will be documented when applicable. RunnerDeck is proprietary freeware under the existing [RunnerDeck Freeware License](../LICENSE); public accessibility does not grant source-code or redistribution rights. Public feedback, suggestions and use-case ideas are welcome through the [Organization Hub feedback templates](https://github.com/RunnerDeck/.github/issues/new/choose). For sensitive reports, follow the [security guidance](https://github.com/RunnerDeck/.github/blob/main/SECURITY.md).

## Product platforms and planned capabilities

The desktop editions are the current development focus. Server and Hybrid are experimental future directions, not available editions or commitments to a release date.

These are intended capabilities. Individual features may be incomplete, unavailable or subject to change until verified and documented in a public release.

### Windows

**Status:** In development.

Graphical runner administration, monitoring and diagnostics on Windows.

### Linux

**Status:** In development.

Graphical runner administration and platform-specific integration on Linux.

### Runner Management

Configure, organize and monitor self-hosted runners and their lifecycle.

### GitHub Actions

View connected repositories, GitHub Actions workflows and runner information.

Inspect workflow runs, job status, results and execution logs.

### Monitoring & Diagnostics

Monitor host resources, including CPU, memory and storage.

Analyze logs, identify common issues and support troubleshooting.

### AI-assisted Diagnostics

Explore optional local and online AI-assisted analysis, with user-controlled configuration.

### Security & Credentials

Support secure credential handling, permissions and privacy-conscious operation.

### Settings & Notifications

Support customizable preferences and an accessible management experience.

Provide configurable status updates, warnings and alerts.

See the [technical direction](ARCHITECTURE.md) and [development roadmap](ROADMAP.md) for the proposed architecture and planned delivery stages.

## Project and organization navigation

<p align="center"><strong>Independent desktop platform for GitHub Actions self-hosted runner management.</strong></p>

<p align="center"><strong>IN DEVELOPMENT</strong> &nbsp;·&nbsp; Windows &amp; Linux target platforms &nbsp;·&nbsp; Self-hosted GitHub Actions</p>

> **Development status:** RunnerDeck is under active development. This page describes the project vision and intended capabilities, not a feature-complete or production-ready release.

<p align="center">
  <a href="https://github.com/RunnerDeck">Organization</a> &nbsp;·&nbsp;
  <a href="https://github.com/RunnerDeck/RunnerDeck">Project</a> &nbsp;·&nbsp;
  <a href="https://github.com/RunnerDeck/.github/tree/branding/v1.7-neon-evolution">Organization Hub RC1</a> &nbsp;·&nbsp;
  <a href="https://github.com/orgs/RunnerDeck/repositories">Repositories</a>
</p>

<p align="center"><a href="README.md">Documentation</a> · <a href="ROADMAP.md">Roadmap</a> · <a href="../LICENSE">License</a> · <a href="https://github.com/RunnerDeck/.github/issues/new/choose">Feedback</a> · <a href="https://github.com/RunnerDeck/.github/tree/branding/v1.7-neon-evolution/design-system">Design system</a></p>

[What is RunnerDeck?](README.md#what-is-runnerdeck)

[Design principles](ARCHITECTURE.md#design-principles)

[Development direction](ROADMAP.md#development-direction)

<p align="center"><a href="https://github.com/RunnerDeck/RunnerDeck/releases">Releases / future downloads</a> · No software download announced.</p>

<p align="center"><a href="https://github.com/RunnerDeck/.github/blob/branding/v1.7-neon-evolution/profile/BRANDING.md">Brand system v1.7 RC1 (preview)</a> · <a href="https://github.com/RunnerDeck/.github/tree/branding/v1.7-neon-evolution/design-system">Technical Design System</a> · <a href="https://www.githubstatus.com/">GitHub Status</a> · <a href="https://docs.github.com/en/actions">Actions documentation</a></p>

Please do not publish access tokens, API keys, private logs or sensitive infrastructure details.

Use the [Organization Hub feedback tracker](https://github.com/RunnerDeck/.github/issues/new/choose). Keep security concerns private according to [security guidance](https://github.com/RunnerDeck/.github/blob/main/SECURITY.md). No source tree or executable workflow is introduced by this documentation setup.

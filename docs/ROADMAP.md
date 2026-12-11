# Development roadmap

<p align="center"><img src="https://raw.githubusercontent.com/RunnerDeck/.github/5d7450bfc48041417368005139f7758ff4bce67c/profile/assets/neon-v1.7/org07/headers/roadmap.svg" alt="Development roadmap — Planned milestones and delivery evidence" width="100%" /></p>

[Product overview](../README.md) · [Documentation index](README.md) · [Organization Hub](https://github.com/RunnerDeck/.github/tree/branding/v1.7-neon-evolution)

A directional plan, not a release schedule. No completed product implementation is inferred from documentation.

| Stage | Focus | Evidence needed |
| --- | --- | --- |
| Foundation | C++/wxWidgets, CMake, Windows/MSVC and Linux/GCC environment | Verified builds and dependency inventory on both platforms |
| Desktop core | Runner configuration, lifecycle and GitHub workflow visibility | Authorized integration tests and error-handling evidence |
| Diagnostics | Host monitoring, connectivity, logs and settings | Reproducible tests with sanitized fixtures |
| Security and usability | Credential storage, permissions, accessible UI and notifications | Security review and user-facing validation |
| Release readiness | Packaging, licensing, installation and documentation | Signed-off platform tests and verified distribution artifacts |
| Optional extensions | AI assistance and permission-based remote control | Separate scope, security and feasibility review |

Windows and Linux desktop foundations are the current focus. Server and Hybrid concepts remain experimental and paused. AI-assisted diagnostics are planned. Record status changes only when evidence exists. See [release readiness](RELEASE-READINESS.md).

## Development direction

1. Build and validate the desktop foundations for Windows and Linux.
2. Expand runner management, monitoring, diagnostics and configuration.
3. Prepare verified public releases and user documentation.
4. Evaluate the feasibility of experimental Server and Hybrid editions separately.

This roadmap is directional and may change as development and testing progress. Remote control is a planned capability, with its exact scope and supported deployment modes subject to security review and validation. Server and Hybrid development is currently paused.

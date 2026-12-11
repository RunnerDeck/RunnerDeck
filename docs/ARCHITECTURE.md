# Technical direction

<p align="center"><img src="https://raw.githubusercontent.com/RunnerDeck/.github/5d7450bfc48041417368005139f7758ff4bce67c/profile/assets/neon-v1.7/org07/headers/architecture.svg" alt="Technical direction — Proposed desktop architecture" width="100%" /></p>

[Product overview](../README.md) · [Documentation index](README.md) · [Organization Hub](https://github.com/RunnerDeck/.github/tree/branding/v1.7-neon-evolution)

**Status: proposed architecture.** Based on existing public project direction. No source code or implementation is asserted.

```mermaid
flowchart TD
    UI[Desktop UI - wxWidgets] --> Core[Application services]
    Core --> GitHub[GitHub integration]
    Core --> Runner[Authorized runner controls]
    Core --> Diag[Diagnostics and monitoring]
    Core --> Store[Credential and settings boundary]
    Diag -. optional planned .-> AI[AI-assisted diagnostics]
```

| Layer | Proposed responsibility |
| --- | --- |
| Presentation | Cross-platform desktop UI, accessible navigation and status |
| Application services | Coordinate user-authorized operations and error handling |
| GitHub integration | Scoped API access and workflow/runner information |
| Host integration | OS-specific runner lifecycle and resource inspection |
| Diagnostics | Sanitized events, reproducible checks and actionable errors |
| Credential boundary | Platform-appropriate secure storage and least-privilege access |

Technology targets: C++ and wxWidgets; CMake; MSVC on Windows; GCC on Linux. Central visual tokens are maintained in the [design system](https://github.com/RunnerDeck/.github/tree/main/design-system), with native toolkit mapping still pending.

Remote control requires explicit authorization, encrypted transport, scoped permissions and auditable actions; do not assume remote access is enabled. AI integrations remain optional and user-controlled. Server/Hybrid are paused. Detailed design decisions require implementation evidence and security review.

## Design principles

- **Desktop-first:** make everyday runner administration approachable without requiring a dedicated management server.
- **Cross-platform:** design for Windows and Linux while respecting platform-specific requirements.
- **User control:** keep configuration, credentials and optional integrations under the user's control.
- **Secure remote control:** design remote access around explicit authorization, encrypted connections, scoped permissions and auditable actions; do not assume remote access is enabled by default.
- **Security and reliability:** prioritize safe defaults, predictable behavior and validation.
- **Modular architecture:** allow functionality to evolve without requiring every optional component.
- **Responsible AI integration:** treat AI-assisted diagnostics as optional support rather than a requirement.

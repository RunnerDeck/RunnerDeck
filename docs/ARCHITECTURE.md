<h1 align="center"><img src="https://raw.githubusercontent.com/RunnerNerve/.github/848477c747b8edca189d08ffc99eb1a38374293d9be31e2658e2d05eff0f9810/profile/assets/neon-v1.9-runnernerve/banners/architecture.png" alt="RunnerNerve — Technical Architecture" width="100%" /></h1>

[Product overview](../README.md) · [Documentation index](README.md) · [Organization Hub](https://github.com/RunnerNerve/.github)

**Status: Rust migration in development.** This is the intended Windows and Linux architecture, not a released feature set.

```mermaid
flowchart TD
    UI[Desktop UI - Rust prototype] --> Core[Application services]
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

Development uses Rust and Cargo. Slint is being evaluated for the desktop interface. Windows and Linux builds and graphical checks are verified separately. Central visual tokens are maintained in the [design system](https://github.com/RunnerNerve/.github/tree/main/design-system), with native toolkit mapping still pending.

Remote control requires explicit authorization, encrypted transport, scoped permissions and auditable actions; do not assume remote access is enabled. AI integrations remain optional and user-controlled. Server/Hybrid are paused. Detailed design decisions require implementation evidence and security review.

## Design principles

- **Desktop-first:** make everyday runner administration approachable without requiring a dedicated management server.
- **Cross-platform:** design for Windows and Linux while respecting platform-specific requirements.
- **User control:** keep configuration, credentials and optional integrations under the user's control.
- **Secure remote control:** design remote access around explicit authorization, encrypted connections, scoped permissions and auditable actions; do not assume remote access is enabled by default.
- **Security and reliability:** prioritize safe defaults, predictable behavior and validation.
- **Modular architecture:** allow functionality to evolve without requiring every optional component.
- **Responsible AI integration:** treat AI-assisted diagnostics as optional support rather than a requirement.

---

<p align="center"><sub>Independent project · Proprietary freeware · Neon v1.9 RunnerNerve · Limited visual acceptance</sub></p>

<p align="center"><sub>Keep credentials, API keys, private logs and infrastructure details out of public issues. <a href="https://github.com/RunnerNerve/.github/blob/main/SECURITY.md">Security guidance</a></sub></p>

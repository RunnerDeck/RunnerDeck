# Technical direction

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

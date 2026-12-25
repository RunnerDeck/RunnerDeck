<h1 align="center"><img src="https://raw.githubusercontent.com/RunnerNerve/.github/6b28cea29a63dc4e98f08647b6027428acc0ed0d2e374e6f7b2ff19b6a269ebf/profile/assets/neon-v1.8/banners/roadmap.png" alt="RunnerNerve — Development Roadmap" width="100%" /></h1>

[Product overview](../README.md) · [Documentation index](README.md) · [Organization Hub](https://github.com/RunnerNerve/.github)

Updated 25 December 2026. A directional development plan, not a release schedule or a guarantee of features.

## Current development status

**In development - internal desktop testing only.** RunnerNerve uses Rust, Cargo and Slint for its Windows and Linux desktop application. A controlled synthetic test baseline has been qualified; ongoing candidates are checked separately and are not promoted when required checks are unfinished. The desktop interface, local runner inventory and local diagnostic/logging foundations are under active development. Prototype values and unavailable actions must not be presented as live functionality.

No public desktop release, download, production deployment or verified live runner-management capability is announced here. GitHub Actions is the first planned integration. Windows and Linux desktop support remains the initial delivery focus.

## Development roadmap

| Order | Area | Direction and evidence needed |
| --- | --- | --- |
| 1 | Desktop foundation and visual quality | Refine the independent RunnerNerve brand, responsive window and navigation, runner list/table views, search and filters, scrolling, dashboard and settings layout. Verify actual Windows and Linux desktop interaction, accessibility, scaling and regressions. |
| 2 | Storage and settings | Dedicated storage overview for drives, capacity, free space and runner/log/cache/artifact usage; configurable storage locations and categorized settings. Validate safe paths, local persistence and error states before enabling actions. |
| 3 | Runner inventory and lifecycle | Recognize local self-hosted runners, add and persist approved entries, then enable verified online/offline status, start, stop and drain. Keep unknown data honest and prevent unauthorized actions. |
| 4 | Monitoring, logs and bug tracking | Real CPU, memory, storage and network metrics; runner performance and health, local event history, searchable logs and grouped bug reports with sanitized diagnostic export. Verify real measurements and safe retention. |
| 5 | GitHub Actions integration | User-controlled account connection, least-privilege local credentials, repository/project and job visibility, runner types and status. Begin read-only; verify permissions, offline states and API errors before considering write operations. |
| 6 | Security, usability and release readiness | Credential protection, permission boundaries, notifications, accessible UI, dependency/license review, packaging, update/removal tests and a verified public release process. See [release readiness](RELEASE-READINESS.md). |

The order may be adjusted to resolve blockers and keep the main desktop test baseline stable. Every new build must pass the applicable regression and platform checks before it is treated as qualified.

## Future extensions - not implemented

- **GitLab Runner integration:** planned additional CI/CD provider after the GitHub Actions foundation. Evaluate GitLab.com and GitLab Self-Managed, project/group/instance runners, secure account connections, runner discovery and read-only job/status visibility using the [official GitLab Runner documentation](https://docs.gitlab.com/runner/) and [Runners API](https://docs.gitlab.com/api/runners/). Supported features and delivery timing remain unconfirmed.
- **Scalable runner management:** evaluate larger runner fleets, safe capacity management and controlled on-demand runner provisioning, subject to resource and security validation.
- **AI-assisted diagnostics:** optional local-first assistance to find and explain bugs and propose fixes, with explicit user control. Any native background interaction remains experimental and requires separate safety review.
- **Local security diagnostics:** investigate detection of suspicious activity, malware and unauthorized access; no claim of antivirus replacement or automatic cleanup.
- **Server and Hybrid editions:** experimental concepts remain paused pending the desktop foundation, a separate scope decision and verified security and platform tests.

These are future plans, not currently available integrations or capabilities. RunnerNerve is an independent project and is not an official product of GitHub or GitLab.

---

<p align="center"><sub>Independent project · Proprietary freeware · Neon v1.8 · Limited visual acceptance</sub></p>

<p align="center"><sub>Keep credentials, API keys, private logs and infrastructure details out of public issues. <a href="https://github.com/RunnerNerve/.github/blob/main/SECURITY.md">Security guidance</a></sub></p>

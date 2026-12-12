# Release readiness

<p align="center"><img src="https://raw.githubusercontent.com/RunnerDeck/.github/f9ad489ace9b84869a63cb2ddf424d6e9aa38442/profile/assets/neon-v1.7/final02/headers/release.svg" alt="Release readiness — Required acceptance gates" width="480" /></p>

[Product overview](../README.md) · [Documentation index](README.md) · [Organization Hub](https://github.com/RunnerDeck/.github)

No release is claimed by this document. The following proposed gates apply before any authorized public distribution.

- [ ] Scope and supported platform versions documented.
- [ ] Windows and Linux builds independently validated where included.
- [ ] Dependency and third-party license inventory reviewed.
- [ ] Credential handling, authorization and sensitive logging reviewed.
- [ ] Installer, update and removal paths tested.
- [ ] Release artifacts verified with SHA-256 or stronger; signing policy decided and documented.
- [ ] Release notes, known limitations and support route published.
- [ ] Distribution authorized under the existing [RunnerDeck Freeware License](../LICENSE).

Record actual test results, versions, artifact checksums and approval before marking gates complete. Do not publish placeholder installers or imply production readiness. CI workflows, signing credentials and runner infrastructure are not created by this document.

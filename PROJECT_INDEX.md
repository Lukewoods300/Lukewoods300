# Project Intelligence Index

This repository is the portfolio-level directory for the projects in the Lukewoods300 account. It is an orientation and routing layer for humans and AI agents, not a duplicate of each project's implementation documentation.

## How an agent should use this index

1. Identify the target repository and task domain below.
2. Read that repository's `AGENTS.md` first, then `README.md` and `docs/AI_CONTEXT.md`.
3. Inspect the current source, tests, manifests, and runtime configuration before proposing implementation details. Documentation is a navigation aid, not proof that behavior is implemented.
4. Follow the target project's constraints and validation commands. Do not transfer assumptions from one project to another.
5. In the result, distinguish facts observed in source, test evidence, documentation claims, and unverified assumptions.

## Source-of-truth order

When sources disagree, use this order and report the discrepancy:

1. Current executable implementation and runtime configuration.
2. Automated tests and verified fixtures.
3. Build/package manifests and dependency declarations.
4. Architecture and AI-context documentation.
5. README and user-facing documentation.
6. Historical issues, pull requests, and commit messages.
7. Agent inference or assumptions.

A test only proves the behavior it actually exercises. A documentation statement is not implementation evidence by itself.

## Project registry

| Project | Repository | Purpose | Primary stack | Start here |
|---|---|---|---|---|
| Atlas | [Lukewoods300/Atlas](https://github.com/Lukewoods300/Atlas) | Local-first browser new-tab workspace for pages, collections, links, notes, and search; optional shared storage across supported browsers | JavaScript, HTML/CSS, Python native-messaging host | [AI context](https://github.com/Lukewoods300/Atlas/blob/main/docs/AI_CONTEXT.md) · [README](https://github.com/Lukewoods300/Atlas/blob/main/README.md) |
| Poly | [Lukewoods300/Poly](https://github.com/Lukewoods300/Poly) | Local Polymarket sports-market screener and LLM analysis-input exporter | Python/Flask, HTML/JavaScript | [AI context](https://github.com/Lukewoods300/Poly/blob/main/docs/AI_CONTEXT.md) · [README](https://github.com/Lukewoods300/Poly/blob/main/README.md) |
| Waystation | [Lukewoods300/Waystation](https://github.com/Lukewoods300/Waystation) | Native macOS binaural audio generator driven by declarative JSON session definitions | Swift, SwiftPM, SwiftUI, audio/DSP frameworks | [AI context](https://github.com/Lukewoods300/Waystation/blob/main/docs/AI_CONTEXT.md) · [README](https://github.com/Lukewoods300/Waystation/blob/main/README.md) |
| MacH | [Lukewoods300/MacH](https://github.com/Lukewoods300/MacH) | Read-only macOS inventory and security-posture inspection with redacted Markdown/JSON reports and snapshots | Swift, SwiftPM, Foundation, SwiftUI | [AI context](https://github.com/Lukewoods300/MacH/blob/main/docs/AI_CONTEXT.md) · [README](https://github.com/Lukewoods300/MacH/blob/main/README.md) |

## Project boundaries and agent routing

### Atlas

**Preserve:** local-first operation, browser-storage fallback, user data and migration integrity, explicit conflict handling, minimal extension permissions, and the documented native-host message/file limits.

**Route tasks:**
- UI, state, import/export, and migrations → `extension/app.js` and related extension files.
- Effects and motion → `extension/entropy.js`, styles, and reduced-motion behavior.
- Shared storage and reconnect/conflict handling → `extension/sync.js` plus `native-host/atlas_host.py`.
- Browser registration/install/uninstall → `native-host/install.py`.
- Host regression tests → `native-host/test_host.py`.

**Validation:** `python3 native-host/test_host.py`; browser-local and native-host modes require manual browser verification when touched. See the repository AI context for detailed change-impact guidance.

### Poly

**Preserve:** the boundary between market screening/ranking and independent probability/value analysis. A ranking score is not a win probability, fair value, edge, recommendation, or expected value. Never invent prices, books, liquidity, timestamps, lineups, injuries, or other external facts.

**Route tasks:**
- Discovery, normalization, classification, admission, scoring, slate selection, caching, API → `app.py`.
- Browser presentation and prompt export → `templates/index.html` plus backend response/export code.
- Runtime dependencies → `requirements.txt`.

**Validation:** inspect actual tests before choosing a test command; use Python syntax compilation for relevant changed modules at minimum. Validate response shape and market/time boundary cases when those contracts change. See the repository AI context for the required source-backed scoring and market-semantics reference.

### Waystation

**Preserve:** macOS 13 deployment compatibility and the project's supported Xcode 15.2 / Swift 5.9.x ceiling; declarative session data; deterministic audio behavior; real-time rendering constraints; clean playback lifecycle and resource release.

**Route tasks:**
- Package/platform/target graph → `Package.swift`.
- App composition and UI → `Sources/WaystationAudio/App/` and `Views/`.
- Audio device/engine → `Sources/WaystationAudioCore/Audio/`.
- DSP and render primitives → `Sources/WaystationAudioCore/DSP/`.
- Session/settings models → `Sources/WaystationAudioCore/Models/`.
- Persistence and orchestration → `Sources/WaystationAudioCore/Services/`.
- JSON contract → `docs/LIBRARY_JSON_GUIDE.md`, `docs/library-item.schema.json`, and `docs/examples/`.

**Validation:** `swift test` and, when appropriate, `swift build`; record the actual Swift/Xcode/OS versions. Do not claim audio quality or performance from a successful build alone.

### MacH

**Preserve:** unprivileged read-only inspection, explicit command allowlists, bounded process execution, constrained filesystem writes, redaction by default on shareable reports, and honest reporting of partial visibility. Do not claim malware-free status or complete security coverage.

**Route tasks:**
- CLI entry → `Sources/mac-health/main.swift`.
- Viewer → `Sources/MacHealthViewer/`.
- Orchestration → `Sources/MacHealthCore/Engine/InspectionEngine.swift`.
- Collectors → `Sources/MacHealthCore/Modules/`.
- Process boundary → `Sources/MacHealthCore/Security/SafeRunner.swift`.
- Redaction → `Sources/MacHealthCore/Security/RedactionEngine.swift`.
- Reports → `Sources/MacHealthCore/Reporting/`.
- Snapshots → `Sources/MacHealthCore/Snapshots/SnapshotManager.swift`.
- Security documentation → `docs/SECURITY_AUDIT.md` and `docs/LIMITATIONS.md`.

**Validation:** `./build.sh` and `./test.sh` (or verified SwiftPM equivalents). Use synthetic fixtures; review positive and negative security cases and inspect generated output before sharing.

## Documentation status vocabulary

Use these labels in project documentation when ambiguity could mislead an agent:

- **IMPLEMENTED** — behavior exists in current source.
- **VERIFIED** — behavior was exercised by a named test or reproducible check; state which one.
- **DOCUMENTED** — described in project documentation but not independently verified.
- **PLANNED** — intended work that is not implemented.
- **UNVERIFIED** — plausible or reported behavior without current source/test evidence.

Do not label a feature VERIFIED merely because it is documented or because a build succeeds.

## Maintenance

- Keep this index short and navigational. Detailed schemas, algorithms, subsystem contracts, and change-impact maps belong in the project repositories.
- Update this registry when a project is added, renamed, archived, or materially changes stack/purpose.
- When a project's architecture changes, update its `docs/AI_CONTEXT.md` and relevant subsystem docs first, then update this index only if its routing information changed.
- Do not store credentials, personal machine data, local paths, exported user data, or secrets here.

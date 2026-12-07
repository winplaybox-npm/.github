<div align="center">

# WinPlayBox NPM

**Small, typed, well-tested developer tools — published to the registry your stack already uses.**

[![npm](https://img.shields.io/badge/npm-24_packages-cb3837?style=for-the-badge&logo=npm&logoColor=white)](https://www.npmjs.com/~sbmistry1447)
[![PyPI](https://img.shields.io/badge/PyPI-1-3775A9?style=for-the-badge&logo=pypi&logoColor=white)](https://pypi.org/project/python-env-contract/)
[![crates.io](https://img.shields.io/badge/crates.io-1-e6b14c?style=for-the-badge&logo=rust&logoColor=white)](https://crates.io/crates/cargo-publish-surface-audit)
[![Packagist](https://img.shields.io/badge/Packagist-1-F28D1A?style=for-the-badge&logo=packagist&logoColor=white)](https://packagist.org/packages/winplaybox/composer-plugin-guard)
[![Go](https://img.shields.io/badge/Go-2-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://pkg.go.dev/github.com/winplaybox-npm)
[![Maven Central](https://img.shields.io/badge/Maven_Central-3-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)](https://central.sonatype.com/namespace/io.github.winplaybox)

[Website](https://winplaybox.in/) · [All repositories](https://github.com/orgs/winplaybox-npm/repositories) · [Contact](mailto:winplaybox@gmail.com)

</div>

---

### Why these packages

- **TypeScript-first** — strict types, ESM + CJS builds, no `any` in public APIs.
- **Zero or minimal dependencies** — less supply-chain risk, smaller installs.
- **Safe by default** — secrets are redacted, inputs are never mutated, limits are enforced.
- **Trusted publishing** — every release is built and published from GitHub Actions via OIDC. No long-lived tokens.
- **Maintained** — CI on Linux, macOS and Windows; Dependabot updates are checked and merged daily.

---

### Security & CI

| Package | Version | What it does |
| --- | --- | --- |
| [`secret-pattern-scanner`](https://www.npmjs.com/package/secret-pattern-scanner) | [![npm](https://img.shields.io/npm/v/secret-pattern-scanner?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/secret-pattern-scanner) | Offline secret scanner for source and build artifacts. JSON/SARIF output, values never printed. |
| [`github-actions-policy-lint`](https://www.npmjs.com/package/github-actions-policy-lint) | [![npm](https://img.shields.io/npm/v/github-actions-policy-lint?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/github-actions-policy-lint) | Lint GitHub Actions workflows: unpinned actions, broad permissions, script injection. |
| [`log-redaction-core`](https://www.npmjs.com/package/log-redaction-core) | [![npm](https://img.shields.io/npm/v/log-redaction-core?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/log-redaction-core) | Structured log redaction with mask / hash / remove policies. |
| [`@winplaybox/webhook-signature-kit`](https://www.npmjs.com/package/@winplaybox/webhook-signature-kit) | [![npm](https://img.shields.io/npm/v/@winplaybox/webhook-signature-kit?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/@winplaybox/webhook-signature-kit) | Provider-neutral HMAC webhook verification with replay protection. |
| [`db-schema-drift-check`](https://www.npmjs.com/package/db-schema-drift-check) | [![npm](https://img.shields.io/npm/v/db-schema-drift-check?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/db-schema-drift-check) | Read-only database schema drift detection with classified diffs. |

### Runtime utilities

| Package | Version | What it does |
| --- | --- | --- |
| [`fetch-resilience-kit`](https://www.npmjs.com/package/fetch-resilience-kit) | [![npm](https://img.shields.io/npm/v/fetch-resilience-kit?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/fetch-resilience-kit) | Typed `fetch` with safe retries, timeouts, Retry-After and cancellation. |
| [`@winplaybox/node-env-guard`](https://www.npmjs.com/package/@winplaybox/node-env-guard) | [![npm](https://img.shields.io/npm/v/@winplaybox/node-env-guard?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/@winplaybox/node-env-guard) | Validated, typed, immutable and redacted environment config for Node.js. |
| [`safe-json-patch`](https://www.npmjs.com/package/safe-json-patch) | [![npm](https://img.shields.io/npm/v/safe-json-patch?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/safe-json-patch) | Immutable RFC 6902 JSON Patch with prototype-pollution protection. |
| [`ai-stream-schema-guard`](https://www.npmjs.com/package/ai-stream-schema-guard) | [![npm](https://img.shields.io/npm/v/ai-stream-schema-guard?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/ai-stream-schema-guard) | Validate streamed LLM structured output incrementally. |
| [`browser-storage-schema`](https://www.npmjs.com/package/browser-storage-schema) | [![npm](https://img.shields.io/npm/v/browser-storage-schema?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/browser-storage-schema) | Typed, versioned localStorage/sessionStorage with migrations. |
| [`deterministic-test-fixtures`](https://www.npmjs.com/package/deterministic-test-fixtures) | [![npm](https://img.shields.io/npm/v/deterministic-test-fixtures?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/deterministic-test-fixtures) | Seeded, reproducible test data independent of clock, timezone and locale. |
| [`ffprobe-contract`](https://www.npmjs.com/package/ffprobe-contract) | [![npm](https://img.shields.io/npm/v/ffprobe-contract?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/ffprobe-contract) | Validate FFprobe JSON against declarative media delivery contracts. |

### UI frameworks

| Package | Version | What it does |
| --- | --- | --- |
| [`react-async-state-kit`](https://www.npmjs.com/package/react-async-state-kit) | [![npm](https://img.shields.io/npm/v/react-async-state-kit?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/react-async-state-kit) | Race-safe async state for React with AbortSignal and stale-request protection. |
| [`vue-a11y-state-kit`](https://www.npmjs.com/package/vue-a11y-state-kit) | [![npm](https://img.shields.io/npm/v/vue-a11y-state-kit?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/vue-a11y-state-kit) | Headless, SSR-safe Vue 3 composables for accessible disclosure and selection. |

### Office.js add-ins

| Package | Version | What it does |
| --- | --- | --- |
| [`office-addin-context-kit`](https://www.npmjs.com/package/office-addin-context-kit) | [![npm](https://img.shields.io/npm/v/office-addin-context-kit?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/office-addin-context-kit) | Typed Office.js readiness, host/platform and requirement-set helpers. |
| [`office-word-template-contract`](https://www.npmjs.com/package/office-word-template-contract) | [![npm](https://img.shields.io/npm/v/office-word-template-contract?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/office-word-template-contract) | Declarative contracts for Word content controls. |
| [`office-excel-workbook-contract`](https://www.npmjs.com/package/office-excel-workbook-contract) | [![npm](https://img.shields.io/npm/v/office-excel-workbook-contract?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/office-excel-workbook-contract) | Read-only structure contracts for Excel workbooks. |

### React Native

| Package | Version | What it does |
| --- | --- | --- |
| [`react-native-admob-alpha`](https://www.npmjs.com/package/react-native-admob-alpha) | [![npm](https://img.shields.io/npm/v/react-native-admob-alpha?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/react-native-admob-alpha) | Google AdMob banners, interstitials and rewarded ads. |
| [`react-native-in-apps-reviews`](https://www.npmjs.com/package/react-native-in-apps-reviews) | [![npm](https://img.shields.io/npm/v/react-native-in-apps-reviews?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/react-native-in-apps-reviews) | Native in-app review flow for Play Store and App Store. |
| [`wpb-react-native-in-app-updates`](https://www.npmjs.com/package/wpb-react-native-in-app-updates) | [![npm](https://img.shields.io/npm/v/wpb-react-native-in-app-updates?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/wpb-react-native-in-app-updates) | Android in-app updates via Play Core. |
| [`react-native-control-volume`](https://www.npmjs.com/package/react-native-control-volume) | [![npm](https://img.shields.io/npm/v/react-native-control-volume?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/react-native-control-volume) | Read/set device volume and listen to hardware buttons. |
| [`react-native-installed-getapps`](https://www.npmjs.com/package/react-native-installed-getapps) | [![npm](https://img.shields.io/npm/v/react-native-installed-getapps?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/react-native-installed-getapps) | List installed Android apps with version, icon and size. |
| [`rn-imei`](https://www.npmjs.com/package/rn-imei) | [![npm](https://img.shields.io/npm/v/rn-imei?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/rn-imei) | Read the device IMEI on Android. |
| [`shadowking`](https://www.npmjs.com/package/shadowking) | [![npm](https://img.shields.io/npm/v/shadowking?style=flat-square&color=cb3837&label=)](https://www.npmjs.com/package/shadowking) | One-line box shadows for images and elements. |

### Beyond JavaScript

| Package | Registry | Install |
| --- | --- | --- |
| [python-env-contract](https://github.com/winplaybox-npm/python-env-contract) | [![PyPI](https://img.shields.io/pypi/v/python-env-contract?style=flat-square&label=PyPI)](https://pypi.org/project/python-env-contract/) | `pip install python-env-contract` |
| [pypi-provenance-policy](https://github.com/winplaybox-npm/pypi-provenance-policy) | [![PyPI](https://img.shields.io/pypi/v/pypi-provenance-policy?style=flat-square&label=PyPI)](https://pypi.org/project/pypi-provenance-policy/) | `pip install pypi-provenance-policy` |
| [cargo-publish-surface-audit](https://github.com/winplaybox-npm/cargo-publish-surface-audit) | [![crates.io](https://img.shields.io/crates/v/cargo-publish-surface-audit?style=flat-square&label=crates.io)](https://crates.io/crates/cargo-publish-surface-audit) | `cargo install cargo-publish-surface-audit` |
| [composer-plugin-guard](https://github.com/winplaybox-npm/composer-plugin-guard) | [![Packagist](https://img.shields.io/packagist/v/winplaybox/composer-plugin-guard?style=flat-square&label=Packagist)](https://packagist.org/packages/winplaybox/composer-plugin-guard) | `composer require --dev winplaybox/composer-plugin-guard` |
| [go-embed-audit](https://github.com/winplaybox-npm/go-embed-audit) | [![Go](https://img.shields.io/github/v/tag/winplaybox-npm/go-embed-audit?style=flat-square&label=Go)](https://pkg.go.dev/github.com/winplaybox-npm/go-embed-audit) | `go install github.com/winplaybox-npm/go-embed-audit/cmd/go-embed-audit@latest` |
| [go-build-matrix-audit](https://github.com/winplaybox-npm/go-build-matrix-audit) | [![Go](https://img.shields.io/github/v/tag/winplaybox-npm/go-build-matrix-audit?style=flat-square&label=Go)](https://pkg.go.dev/github.com/winplaybox-npm/go-build-matrix-audit) | `go install github.com/winplaybox-npm/go-build-matrix-audit/cmd/go-build-matrix-audit@latest` |
| [jvm-json-compat-testkit](https://github.com/winplaybox-npm/jvm-json-compat-testkit) | [![Maven Central](https://img.shields.io/maven-central/v/io.github.winplaybox/jvm-json-compat-testkit?style=flat-square&label=Maven)](https://central.sonatype.com/artifact/io.github.winplaybox/jvm-json-compat-testkit) | `testImplementation("io.github.winplaybox:jvm-json-compat-testkit:0.1.0")` |
| [service-loader-contract-maven-plugin](https://github.com/winplaybox-npm/service-loader-contract-maven-plugin) | [![Maven Central](https://img.shields.io/maven-central/v/io.github.winplaybox/service-loader-contract-maven-plugin?style=flat-square&label=Maven)](https://central.sonatype.com/artifact/io.github.winplaybox/service-loader-contract-maven-plugin) | Maven `<plugin>` `io.github.winplaybox:service-loader-contract-maven-plugin:0.1.0` |

---

<div align="center">

Found a bug or have an idea? Open an issue in the package's repository. Pull requests are welcome.

<sub>MIT licensed · Built and maintained by <a href="https://winplaybox.in/">WinPlayBox</a></sub>

</div>

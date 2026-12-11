# Internal Detailed Changelog: Huawei Router 5G Monitor

All changes to this project will be documented in this file. This is the detailed changelog, to include non user facing changes and intra-release changes.

> [!IMPORTANT]
>
> ## Authoring Rules for AI Agents & Maintainers (`changelog_format.md`)
>
> 1. **Header Titles (`CF-101`)**: Must be direct, technical noun phrases in the format `Subsystem: Action and Outcome`.
>    - **Banned**: Narrative riddles, poetic titles, full sentences, or literary abstractions ("Establishment", "Overhaul", "A Dead Field", "Advent").
> 2. **Bullet Points (`CF-202`)**: Lead with bold outcome/verdict first (`- **[Subject/Verdict]**: [concrete technical explanation]`).
>    - **Banned**: Conversational storytelling, journey narration ("We noticed...", "After looking into..."), or burying the fix at the end.
> 3. **Voice & Register**: Direct, objective systems engineering prose (US spelling).
> 4. **Granular Bumps Invariance**: Dependency updates must use individual bullets (`- **Validate Bump**: Update <pkg> from <v1> to <v2>`). Never collapse or summarize multiple bumps into one prose sentence.
> 5. **Standard Headings Only (`CF-201`)**: Open with `### Summary`, then use only: Added, Changed, Fixed, Removed, Security, Deprecated, Bumps, Tests, Verified, Notes, Documentation, Deferred, Declined, Known, Records. Never invent synonyms.
> 6. **Problem-First Summary (`CF-203`)**: The `### Summary` opens with what was wrong or missing and why the change was made, then what changed. A bump-only entry or a release entry (`Release:` or `Release -` in its title) is excepted.

---

- [Internal Detailed Changelog: Huawei Router 5G Monitor](#internal-detailed-changelog-huawei-router-5g-monitor)
  - [\[1.2.5-dev1\] - 2026-12-11 - Toolchain, CI, Compatibility \& Documentation: Shared Sync, Pylint HA Checks, and HA 2026.12 Ledger](#125-dev1---2026-12-11---toolchain-ci-compatibility--documentation-shared-sync-pylint-ha-checks-and-ha-202612-ledger)
  - [\[1.2.4\] - 2026-11-16 - Release: Firmware Update \& Network History, SMS Events, and Setup \& Reboot Resilience](#124---2026-11-16---release-firmware-update--network-history-sms-events-and-setup--reboot-resilience)
  - [\[1.2.4-dev19\] - 2026-11-16 - Public Release Notes, Capabilities Dossier, and Sensor Review Reconciliation](#124-dev19---2026-11-16---public-release-notes-capabilities-dossier-and-sensor-review-reconciliation)
  - [\[1.2.4-dev18\] - 2026-11-16 - Documentation: Marketplace README Structure and Verified 2026.11 Steps](#124-dev18---2026-11-16---documentation-marketplace-readme-structure-and-verified-202611-steps)
  - [\[1.2.4-dev17\] - 2026-11-16 - Update Shared CI](#124-dev17---2026-11-16---update-shared-ci)
  - [\[1.2.4-dev16\] - 2026-11-15 - Manifest, Lint \& Diagnostics: HACS Categories, Ruff PLC0415 Resolution, and Per-Endpoint HTTP Statuses](#124-dev16---2026-11-15---manifest-lint--diagnostics-hacs-categories-ruff-plc0415-resolution-and-per-endpoint-http-statuses)
  - [\[1.2.4-dev15\] - 2026-11-15 - Tooling \& Documentation: Ruff PLC0415 Sync, Schema Validation, and Marketplace README](#124-dev15---2026-11-15---tooling--documentation-ruff-plc0415-sync-schema-validation-and-marketplace-readme)
  - [\[1.2.4-dev14\] - 2026-11-13 - Tooling \& CI: Ruff Bump and Validation Suite Task Alignment](#124-dev14---2026-11-13---tooling--ci-ruff-bump-and-validation-suite-task-alignment)
  - [\[1.2.4-dev13\] - 2026-11-10 CI Bump zizmor](#124-dev13---2026-11-10-ci-bump-zizmor)
  - [\[1.2.4-dev12\] - 2026-11-09 - Test Harness: pytest-homeassistant 2026.11.1 on HA 2026.11.1; 1575 Tests at 100% Coverage](#124-dev12---2026-11-09---test-harness-pytest-homeassistant-2026111-on-ha-2026111-1575-tests-at-100-coverage)
  - [\[1.2.4-dev9\] - 2026-10-25 - Access Reference and Task Queue: H165-383 Web Interface Mining Recorded; Status Codes Decoded; Follow-on Sensor Tasks Raised](#124-dev9---2026-10-25---access-reference-and-task-queue-h165-383-web-interface-mining-recorded-status-codes-decoded-follow-on-sensor-tasks-raised)
  - [\[1.2.4-dev8\] - 2026-10-24 - Compatibility, SMS and Diagnostics: basic-information Fallback; Incoming SMS Event Entity; SMS While Stopped Announced; Leak Check Holds Router Values](#124-dev8---2026-10-24---compatibility-sms-and-diagnostics-basic-information-fallback-incoming-sms-event-entity-sms-while-stopped-announced-leak-check-holds-router-values)
  - [\[1.2.4-dev7\] - 2026-10-23 - Access Reference and Task Queue: Radio, Band and Guest WiFi Fields Measured; Queue Refined; Defensive-Behavior Audit Closed](#124-dev7---2026-10-23---access-reference-and-task-queue-radio-band-and-guest-wifi-fields-measured-queue-refined-defensive-behavior-audit-closed)
  - [\[1.2.4-dev6\] - 2026-10-22 - CI Bump ruff PHACC](#124-dev6---2026-10-22---ci-bump-ruff-phacc)
  - [\[1.2.4-dev5\] - 2026-10-17 - Roadmap \& Tasks: Task Queue Single Source Migration and Roadmap Generation](#124-dev5---2026-10-17---roadmap--tasks-task-queue-single-source-migration-and-roadmap-generation)
  - [\[1.2.4-dev4\] - 2026-10-16 - Login, Diagnostics, History and Library: Lockout Read Before Login; Unread Keys and Unwrapped Paths in the Download; Text History and Entity Reset; No Restart Repair](#124-dev4---2026-10-16---login-diagnostics-history-and-library-lockout-read-before-login-unread-keys-and-unwrapped-paths-in-the-download-text-history-and-entity-reset-no-restart-repair)
  - [\[1.2.4-dev3\] - 2026-10-11 - Controls and README: Refusal Messages Translated; Troubleshooting Entries Aligned with ZTE](#124-dev3---2026-10-11---controls-and-readme-refusal-messages-translated-troubleshooting-entries-aligned-with-zte)
  - [\[1.2.4-dev2\] - 2026-10-10 - Sessions, Retries and Outage Window: No Login on a Confirmed Refusal; Reboot and Reconnect Windows; Access Reference by Topic](#124-dev2---2026-10-10---sessions-retries-and-outage-window-no-login-on-a-confirmed-refusal-reboot-and-reconnect-windows-access-reference-by-topic)
  - [\[1.2.4-dev1\] - 2026-10-09 - Login, SMS and Diagnostics: Lockout Outcome Separated; SMS Delete Checked; Phone Tokenization and Capability Values Added](#124-dev1---2026-10-09---login-sms-and-diagnostics-lockout-outcome-separated-sms-delete-checked-phone-tokenization-and-capability-values-added)
  - [\[1.2.4-dev0\] - 2026-10-09 - Documentation: Capabilities Dossier Creation and Comprehensive Changelog Remediation](#124-dev0---2026-10-09---documentation-capabilities-dossier-creation-and-comprehensive-changelog-remediation)
  - [\[1.2.3\] - 2026-10-06 - Release: Refused Endpoint Setup Resilience, Uptime Reconciliation, and Core Coexistence](#123---2026-10-06---release-refused-endpoint-setup-resilience-uptime-reconciliation-and-core-coexistence)
  - [\[1.2.3-dev16\] - 2026-10-05 - Polling Engine: Distinguish Endpoint Refusals from Session Expiry](#123-dev16---2026-10-05---polling-engine-distinguish-endpoint-refusals-from-session-expiry)
  - [\[1.2.3-dev15\] - 2026-10-05 - Dependencies \& Repairs: Dependency Range Widening, Startup Guard, and Restart Repair](#123-dev15---2026-10-05---dependencies--repairs-dependency-range-widening-startup-guard-and-restart-repair)
  - [\[1.2.3-dev14\] - 2026-10-04 - Code Quality: Suppression Allow-List and Repair Flow Return Types](#123-dev14---2026-10-04---code-quality-suppression-allow-list-and-repair-flow-return-types)
  - [\[1.2.3-dev12\] - 2026-10-04 - CI \& Dependencies: Shared Workflow, Toolchain Updates, and Import Sorting](#123-dev12---2026-10-04---ci--dependencies-shared-workflow-toolchain-updates-and-import-sorting)
  - [\[1.2.3-dev11\] - 2026-09-23 - Documentation: Guard Test Table Consolidation and Rationale Relocation](#123-dev11---2026-09-23---documentation-guard-test-table-consolidation-and-rationale-relocation)
  - [\[1.2.3-dev10\] - 2026-09-23 - Compatibility: Minimum Home Assistant 2025.2.0 and Python 3.13 Floor](#123-dev10---2026-09-23---compatibility-minimum-home-assistant-202520-and-python-313-floor)
  - [\[1.2.3-dev9\] - 2026-09-08 - Uptime Reconciliation: Startup Anchor Reconciliation and Storage Store Migration](#123-dev9---2026-09-08---uptime-reconciliation-startup-anchor-reconciliation-and-storage-store-migration)
  - [\[1.2.3-dev8\] - 2026-09-08 - Documentation: Project Complexity and Health Scorecard Tracking](#123-dev8---2026-09-08---documentation-project-complexity-and-health-scorecard-tracking)
  - [\[1.2.3-dev7\] - 2026-09-08 - Architecture \& Refactoring: Latch Consolidation and Coordinator Complexity Reduction](#123-dev7---2026-09-08---architecture--refactoring-latch-consolidation-and-coordinator-complexity-reduction)
  - [\[1.2.3-dev6\] - 2026-09-07 - Device Architecture: Inherited Device Info Standard and Registry Sweep Guard](#123-dev6---2026-09-07---device-architecture-inherited-device-info-standard-and-registry-sweep-guard)
  - [\[1.2.3-dev5\] - 2026-09-07 - Test Infrastructure: Coverage Shortfall Reporting and Entity Resolution Branch Coverage](#123-dev5---2026-09-07---test-infrastructure-coverage-shortfall-reporting-and-entity-resolution-branch-coverage)
  - [\[1.2.3-dev4\] - 2026-09-07 - Diagnostics: Session Churn Elimination and 46-Endpoint Probe Expansion](#123-dev4---2026-09-07---diagnostics-session-churn-elimination-and-46-endpoint-probe-expansion)
  - [\[1.2.3-dev3\] - 2026-09-07 - Diagnostics: Diagnostic Download Evidence, Rejection Capture, and Probe Expansion](#123-dev3---2026-09-07---diagnostics-diagnostic-download-evidence-rejection-capture-and-probe-expansion)
  - [\[1.2.3-dev2\] - 2026-09-07 - CI \& Documentation: Zizmor Toolchain Bump and Data Source Guidance](#123-dev2---2026-09-07---ci--documentation-zizmor-toolchain-bump-and-data-source-guidance)
  - [\[1.2.3-dev1\] - 2026-09-07 - CI \& Tooling: Ruff and PHACC Updates, Consolidated Validation Runner](#123-dev1---2026-09-07---ci--tooling-ruff-and-phacc-updates-consolidated-validation-runner)
  - [\[1.2.2\] - 2026-08-26 - Release: Reauthentication Repair Flow and Default SMS Storage Monitoring](#122---2026-08-26---release-reauthentication-repair-flow-and-default-sms-storage-monitoring)
  - [\[1.2.2-dev7\] - 2026-08-26 - Linting: Test Import Exclusions](#122-dev7---2026-08-26---linting-test-import-exclusions)
  - [\[1.2.2-dev6\] - 2026-08-26 - Documentation: README Repairs and Health Section Alignment](#122-dev6---2026-08-26---documentation-readme-repairs-and-health-section-alignment)
  - [\[1.2.2-dev5\] - 2026-08-26 - Repairs \& Storage: Reauthentication Repair Flow and Default SMS Storage Monitoring](#122-dev5---2026-08-26---repairs--storage-reauthentication-repair-flow-and-default-sms-storage-monitoring)
  - [\[1.2.2-dev4\] - 2026-08-26 - Repairs Platform: Issue Tracking Identifier Removal from Docstrings](#122-dev4---2026-08-26---repairs-platform-issue-tracking-identifier-removal-from-docstrings)
  - [\[1.2.2-dev3\] - 2026-08-26 - Documentation: Comprehensive Changelog Readability and Header Standardization](#122-dev3---2026-08-26---documentation-comprehensive-changelog-readability-and-header-standardization)
  - [\[1.2.2-dev2\] - 2026-08-26 - Documentation: README Repairs Classification Architecture](#122-dev2---2026-08-26---documentation-readme-repairs-classification-architecture)
  - [\[1.2.2-dev1\] - 2026-08-26 - Documentation: Repairs Platform Scope and Frequency Selector Correction](#122-dev1---2026-08-26---documentation-repairs-platform-scope-and-frequency-selector-correction)
  - [\[1.2.1\] - 2026-08-24 - Release: Connection Loss Repair Triggering, Signal Parsing Resilience, and Default Sensor Tuning](#121---2026-08-24---release-connection-loss-repair-triggering-signal-parsing-resilience-and-default-sensor-tuning)
  - [\[1.2.1-dev17\] - 2026-08-24 - Test Suite: Polling Deadline Seam-Test Concurrency Fix](#121-dev17---2026-08-24---test-suite-polling-deadline-seam-test-concurrency-fix)
  - [\[1.2.1-dev16\] - 2026-08-24 - Device Tracker Architecture: Client Device Modeling via via\_device\_id](#121-dev16---2026-08-24---device-tracker-architecture-client-device-modeling-via-via_device_id)
  - [\[1.2.1-dev15\] - 2026-08-24 - Sensor Configuration: Write-Refusal Verification and Rate Sensor Defaults](#121-dev15---2026-08-24---sensor-configuration-write-refusal-verification-and-rate-sensor-defaults)
  - [\[1.2.1-dev14\] - 2026-08-24 - Documentation: Sub-Device and Tracker Architecture Reconciliation](#121-dev14---2026-08-24---documentation-sub-device-and-tracker-architecture-reconciliation)
  - [\[1.2.1-dev13\] - 2026-08-24 - Work Queue: Device Tracker Naming Task Consolidation](#121-dev13---2026-08-24---work-queue-device-tracker-naming-task-consolidation)
  - [\[1.2.1-dev12\] - 2026-08-24 - Code Quality: US English Spelling Standardization](#121-dev12---2026-08-24---code-quality-us-english-spelling-standardization)
  - [\[1.2.1-dev11\] - 2026-08-24 - Work Queue: Root Task Reconciliation and Todo Cleanup](#121-dev11---2026-08-24---work-queue-root-task-reconciliation-and-todo-cleanup)
  - [\[1.2.1-dev10\] - 2026-08-23 - Work Queue: Tasks Folder Restructuring and Issue Migration](#121-dev10---2026-08-23---work-queue-tasks-folder-restructuring-and-issue-migration)
  - [\[1.2.1-dev9\] - 2026-08-23 - Documentation: Repairs Table Correction and Exception Logging Pitfalls](#121-dev9---2026-08-23---documentation-repairs-table-correction-and-exception-logging-pitfalls)
  - [\[1.2.1-dev8\] - 2026-08-23 - Test Suite: Centralized Sensor Manifest Verification Migration](#121-dev8---2026-08-23---test-suite-centralized-sensor-manifest-verification-migration)
  - [\[1.2.1-dev7\] - 2026-08-23 - Connection Resilience: Refused Connection Repair and Non-Finite Signal Value Rejection](#121-dev7---2026-08-23---connection-resilience-refused-connection-repair-and-non-finite-signal-value-rejection)
  - [\[1.2.1-dev6\] - 2026-08-23 - Test Infrastructure: Transport Seam, Depth Checks, and Repair Contracts](#121-dev6---2026-08-23---test-infrastructure-transport-seam-depth-checks-and-repair-contracts)
  - [\[1.2.1-dev5\] - 2026-08-23 - Documentation: Access Methods and Development Guides Synchronized](#121-dev5---2026-08-23---documentation-access-methods-and-development-guides-synchronized)
  - [\[1.2.1-dev4\] - 2026-08-23 - CI \& Tooling: Typing and Test Bumps, Obsidian Gitignore Rule](#121-dev4---2026-08-23---ci--tooling-typing-and-test-bumps-obsidian-gitignore-rule)
  - [\[1.2.1-dev2\] - 2026-08-22 - CI \& Compatibility: Workflow Updates and Platform Support Matrix](#121-dev2---2026-08-22---ci--compatibility-workflow-updates-and-platform-support-matrix)
  - [\[1.2.1-dev1\] - 2026-08-20 - Tooling: Ruff Linter Version Bump](#121-dev1---2026-08-20---tooling-ruff-linter-version-bump)
  - [\[1.2.0\] - 2026-08-20 - Release: New Sensor Entities, Data Projections, Control Switches, and Health Monitoring](#120---2026-08-20---release-new-sensor-entities-data-projections-control-switches-and-health-monitoring)
  - [\[1.2.0-dev77\] - 2026-08-20 - Hardware Verification: Switch Matching and SIM Masking](#120-dev77---2026-08-20---hardware-verification-switch-matching-and-sim-masking)
  - [\[1.2.0-dev73\] - 2026-08-19 - Actions: Encoding-Aware SMS Length Limits](#120-dev73---2026-08-19---actions-encoding-aware-sms-length-limits)
  - [\[1.2.0-dev71\] - 2026-08-19 - Logging: SMS Payload and Phone Number Privacy](#120-dev71---2026-08-19---logging-sms-payload-and-phone-number-privacy)
  - [\[1.2.0-dev70\] - 2026-08-19 - Controls: Switch Write Latching and State Retention](#120-dev70---2026-08-19---controls-switch-write-latching-and-state-retention)
  - [\[1.2.0-dev65\] - 2026-08-19 - Connection Resilience: Connection Repair Strike Limit Alignment](#120-dev65---2026-08-19---connection-resilience-connection-repair-strike-limit-alignment)
  - [\[1.2.0-dev61\] - 2026-08-19 - Sensor Configuration: Transmit Power Guard Band Removal](#120-dev61---2026-08-19---sensor-configuration-transmit-power-guard-band-removal)
  - [\[1.2.0-dev59\] - 2026-08-19 - Hardware Verification: Script Reporting and Contention Coverage](#120-dev59---2026-08-19---hardware-verification-script-reporting-and-contention-coverage)
  - [\[1.2.0-dev58\] - 2026-08-18 - CI and Test Infrastructure: 100% Coverage Threshold Enforcement](#120-dev58---2026-08-18---ci-and-test-infrastructure-100-coverage-threshold-enforcement)
  - [\[1.2.0-dev57\] - 2026-08-18 - Concurrency and Resilience: Bounded Writes and Salvaged Polls](#120-dev57---2026-08-18---concurrency-and-resilience-bounded-writes-and-salvaged-polls)
  - [\[1.2.0-dev56\] - 2026-08-18 - Concurrency and Resilience: Network-Mode Deadlock Fix and Session Recovery](#120-dev56---2026-08-18---concurrency-and-resilience-network-mode-deadlock-fix-and-session-recovery)
  - [\[1.2.0-dev54\] - 2026-08-17 - Diagnostic Health: Severity Enum and Strike Constant Alignment](#120-dev54---2026-08-17---diagnostic-health-severity-enum-and-strike-constant-alignment)
  - [\[1.2.0-dev53\] - 2026-08-17 - Documentation: Accuracy Reconciliation and Stale Guidance Cleanup](#120-dev53---2026-08-17---documentation-accuracy-reconciliation-and-stale-guidance-cleanup)
  - [\[1.2.0-dev52\] - 2026-08-17 - Test Quality: Assertion Audit and Concrete Verification](#120-dev52---2026-08-17---test-quality-assertion-audit-and-concrete-verification)
  - [\[1.2.0-dev51\] - 2026-08-17 - CI \& Tooling: Python Typing Update Removal and Drift Auditor Citations](#120-dev51---2026-08-17---ci--tooling-python-typing-update-removal-and-drift-auditor-citations)
  - [\[1.2.0-dev50\] - 2026-08-17 - Architecture and Roadmap: Client Tracking Opt-Out and Poll Timings](#120-dev50---2026-08-17---architecture-and-roadmap-client-tracking-opt-out-and-poll-timings)
  - [\[1.2.0-dev47\] - 2026-08-17 - Test Coverage: Full Line and Branch Coverage Restoration](#120-dev47---2026-08-17---test-coverage-full-line-and-branch-coverage-restoration)
  - [\[1.2.0-dev46\] - 2026-08-17 - Controls: Network Mode Option List Startup Ordering](#120-dev46---2026-08-17---controls-network-mode-option-list-startup-ordering)
  - [\[1.2.0-dev45\] - 2026-08-17 - Documentation: README Accuracy and Entity Count Reconciliation](#120-dev45---2026-08-17---documentation-readme-accuracy-and-entity-count-reconciliation)
  - [\[1.2.0-dev43\] - 2026-08-17 - Controls: 5G-Only Network Mode and Dynamic Option Discovery](#120-dev43---2026-08-17---controls-5g-only-network-mode-and-dynamic-option-discovery)
  - [\[1.2.0-dev42\] - 2026-08-16 - Controls: Network Mode Write Confirmation and Settling Readbacks](#120-dev42---2026-08-16---controls-network-mode-write-confirmation-and-settling-readbacks)
  - [\[1.2.0-dev40\] - 2026-08-16 - CI and Workflows: Shared CI Workflow Bump](#120-dev40---2026-08-16---ci-and-workflows-shared-ci-workflow-bump)
  - [\[1.2.0-dev39\] - 2026-08-16 - Documentation: Entity Note Hyphenation Fixes](#120-dev39---2026-08-16---documentation-entity-note-hyphenation-fixes)
  - [\[1.2.0-dev38\] - 2026-08-16 - Documentation: Entity Descriptions and Spelling Review](#120-dev38---2026-08-16---documentation-entity-descriptions-and-spelling-review)
  - [\[1.2.0-dev37\] - 2026-08-16 - Roadmap and Documentation: Feature Scoping and Cleanup Limitations](#120-dev37---2026-08-16---roadmap-and-documentation-feature-scoping-and-cleanup-limitations)
  - [\[1.2.0-dev36\] - 2026-08-16 - Documentation: API Access Reference and ODM Metadata Warnings](#120-dev36---2026-08-16---documentation-api-access-reference-and-odm-metadata-warnings)
  - [\[1.2.0-dev35\] - 2026-08-16 - Documentation: Signal Analysis, Automations, and Monitoring Guide](#120-dev35---2026-08-16---documentation-signal-analysis-automations-and-monitoring-guide)
  - [\[1.2.0-dev34\] - 2026-08-16 - Documentation: Entity Reference and 1.2.0 Release Notes](#120-dev34---2026-08-16---documentation-entity-reference-and-120-release-notes)
  - [\[1.2.0-dev33\] - 2026-08-16 - Documentation: Hardware Compatibility and Integration Comparison](#120-dev33---2026-08-16---documentation-hardware-compatibility-and-integration-comparison)
  - [\[1.2.0-dev32\] - 2026-08-16 - Diagnostic Health: Health Error Logging and Entity Reconciliations](#120-dev32---2026-08-16---diagnostic-health-health-error-logging-and-entity-reconciliations)
  - [\[1.2.0-dev31\] - 2026-08-15 - Test Suite: Mutation Testing Triage and SMS Parser Fixes](#120-dev31---2026-08-15---test-suite-mutation-testing-triage-and-sms-parser-fixes)
  - [\[1.2.0-dev30\] - 2026-08-15 - Verification Pass: Live Readback Validation and Timer Callback Tests](#120-dev30---2026-08-15---verification-pass-live-readback-validation-and-timer-callback-tests)
  - [\[1.2.0-dev29\] - 2026-08-15 - Tooling: Ruff Version Bump](#120-dev29---2026-08-15---tooling-ruff-version-bump)
  - [\[1.2.0-dev28\] - 2026-08-15 - Sensor Configuration: Per-Entry Projection Caching and Source Root Resolvers](#120-dev28---2026-08-15---sensor-configuration-per-entry-projection-caching-and-source-root-resolvers)
  - [\[1.2.0-dev27\] - 2026-08-15 - Dependencies: URL Normalization Dependency Removal](#120-dev27---2026-08-15---dependencies-url-normalization-dependency-removal)
  - [\[1.2.0-dev25\] - 2026-08-15 - Test Infrastructure: Entity Hygiene Sweeps and Unverified Write Refresh](#120-dev25---2026-08-15---test-infrastructure-entity-hygiene-sweeps-and-unverified-write-refresh)
  - [\[1.2.0-dev24\] - 2026-08-15 - Test Quality: Regression Proofs for Rounding and Translation Sweeps](#120-dev24---2026-08-15---test-quality-regression-proofs-for-rounding-and-translation-sweeps)
  - [\[1.2.0-dev23\] - 2026-08-15 - Options Flow: Live Updates, Write Confirmations, and Cleanup Button](#120-dev23---2026-08-15---options-flow-live-updates-write-confirmations-and-cleanup-button)
  - [\[1.2.0-dev22\] - 2026-08-15 - Code Quality: Code Review Findings and Action Label Precision](#120-dev22---2026-08-15---code-quality-code-review-findings-and-action-label-precision)
  - [\[1.2.0-dev21\] - 2026-08-15 - Depth Review: SMS Deduplication and Event Payload Contracts](#120-dev21---2026-08-15---depth-review-sms-deduplication-and-event-payload-contracts)
  - [\[1.2.0-dev20\] - 2026-08-15 - Diagnostics and Data Sanitization: Diagnostic Tokens and Address Redaction](#120-dev20---2026-08-15---diagnostics-and-data-sanitization-diagnostic-tokens-and-address-redaction)
  - [\[1.2.0-dev19\] - 2026-08-15 - Test Infrastructure: Mutation Testing Setup and Test Root Resolvers](#120-dev19---2026-08-15---test-infrastructure-mutation-testing-setup-and-test-root-resolvers)
  - [\[1.2.0-dev18\] - 2026-08-15 - Entity Documentation: Explanatory About Attribute Notes on Every Entity](#120-dev18---2026-08-15---entity-documentation-explanatory-about-attribute-notes-on-every-entity)
  - [\[1.2.0-dev17\] - 2026-08-15 - Diagnostics: Router Diagnostics Binary Sensor](#120-dev17---2026-08-15---diagnostics-router-diagnostics-binary-sensor)
  - [\[1.2.0-dev16\] - 2026-08-15 - Controls and Sensors: Master WiFi Radio Switch and Voice Entities](#120-dev16---2026-08-15---controls-and-sensors-master-wifi-radio-switch-and-voice-entities)
  - [\[1.2.0-dev15\] - 2026-08-15 - Polling Engine: Follow-Up Refresh Execution During Polling Pauses](#120-dev15---2026-08-15---polling-engine-follow-up-refresh-execution-during-polling-pauses)
  - [\[1.2.0-dev14\] - 2026-08-15 - Polling Engine: Follow-Up Refresh After Reboot and Reconnect](#120-dev14---2026-08-15---polling-engine-follow-up-refresh-after-reboot-and-reconnect)
  - [\[1.2.0-dev13\] - 2026-08-15 - Controls: Reconnect Button Fix Using Dual Dial Actions](#120-dev13---2026-08-15---controls-reconnect-button-fix-using-dual-dial-actions)
  - [\[1.2.0-dev12\] - 2026-08-15 - Dependencies: Upstream Library Pin Bump to 2.0.1](#120-dev12---2026-08-15---dependencies-upstream-library-pin-bump-to-201)
  - [\[1.2.0-dev11\] - 2026-08-15 - Sensor Expansion: Expanded Entity Set and Monthly Data-Usage Projections](#120-dev11---2026-08-15---sensor-expansion-expanded-entity-set-and-monthly-data-usage-projections)
  - [\[1.2.0-dev10\] - 2026-08-15 - Documentation: Huawei API Access Reference](#120-dev10---2026-08-15---documentation-huawei-api-access-reference)
  - [\[1.2.0-dev9\] - 2026-08-14 - Roadmap: Roadmap Task Alignment](#120-dev9---2026-08-14---roadmap-roadmap-task-alignment)
  - [\[1.2.0-dev8\] - 2026-08-14 - Localization: Stale Translation String Removal](#120-dev8---2026-08-14---localization-stale-translation-string-removal)
  - [\[1.2.0-dev7\] - 2026-08-14 - Quality Scale: Rule Completeness and Structured Exemptions](#120-dev7---2026-08-14---quality-scale-rule-completeness-and-structured-exemptions)
  - [\[1.2.0-dev6\] - 2026-08-14 - Hardware Verification: Write Classification Register and Hardware Test Scripts](#120-dev6---2026-08-14---hardware-verification-write-classification-register-and-hardware-test-scripts)
  - [\[1.2.0-dev5\] - 2026-08-14 - Diagnostics: Sanitizer Leak Fixes for Network and WiFi Secrets](#120-dev5---2026-08-14---diagnostics-sanitizer-leak-fixes-for-network-and-wifi-secrets)
  - [\[1.2.0-dev4\] - 2026-08-14 - Controls: Guest-WiFi Parameter Preservation and Structured Exemptions](#120-dev4---2026-08-14---controls-guest-wifi-parameter-preservation-and-structured-exemptions)
  - [\[1.2.0-dev3\] - 2026-08-14 - Code Quality: Masked-Errors Suppression Audit](#120-dev3---2026-08-14---code-quality-masked-errors-suppression-audit)
  - [\[1.2.0-dev2\] - 2026-08-14 - Documentation: Historical Changelog Sequence Backfill](#120-dev2---2026-08-14---documentation-historical-changelog-sequence-backfill)
  - [\[1.2.0-dev1\] - 2026-08-14 - Architecture and Resilience: Dead Library Calls, Unique ID Scoping, and Entity Cleanup](#120-dev1---2026-08-14---architecture-and-resilience-dead-library-calls-unique-id-scoping-and-entity-cleanup)
  - [\[1.1.3-dev17\] - 2026-08-14 - Documentation: HA Compatibility Guide Addition](#113-dev17---2026-08-14---documentation-ha-compatibility-guide-addition)
  - [\[1.1.3-dev16\] - 2026-08-14 - Dependencies \& CI: Validation Tooling Version Bumps](#113-dev16---2026-08-14---dependencies--ci-validation-tooling-version-bumps)
  - [\[1.1.3-dev15\] - 2026-08-14 - Documentation Phase: Repair Titles, Roadmap, Spelling, Sweep Table](#113-dev15---2026-08-14---documentation-phase-repair-titles-roadmap-spelling-sweep-table)
  - [\[1.1.3-dev14\] - 2026-08-14 - Diagnostic Health: Integration Health Sensor and Signal Guard Bands](#113-dev14---2026-08-14---diagnostic-health-integration-health-sensor-and-signal-guard-bands)
  - [\[1.1.3-dev13\] - 2026-08-14 - UI and Concurrency: Action Icons and Platform Parallel Updates Policy](#113-dev13---2026-08-14---ui-and-concurrency-action-icons-and-platform-parallel-updates-policy)
  - [\[1.1.3-dev12\] - 2026-08-14 - Error Handling and Privacy: Write Failures, Repair Cleanup, and Diagnostics Scrubber](#113-dev12---2026-08-14---error-handling-and-privacy-write-failures-repair-cleanup-and-diagnostics-scrubber)
  - [\[1.1.3-dev11\] - 2026-08-14 - Test Suite: 100% Branch Coverage and Concrete Assertions](#113-dev11---2026-08-14---test-suite-100-branch-coverage-and-concrete-assertions)
  - [\[1.1.3-dev10\] - 2026-08-14 - Architecture and Data Integrity: Increasing State Classes, Modern Sub-Device Links, and Forced Refresh](#113-dev10---2026-08-14---architecture-and-data-integrity-increasing-state-classes-modern-sub-device-links-and-forced-refresh)
  - [\[1.1.3-dev9\] - 2026-08-08 - CI and Test Tooling: Test Branch Coverage and Mutation Testing Setup](#113-dev9---2026-08-08---ci-and-test-tooling-test-branch-coverage-and-mutation-testing-setup)
  - [\[1.1.3-dev8\] - 2026-07-28 - Documentation: Automation Example Glitch Guards and Float Rounding](#113-dev8---2026-07-28---documentation-automation-example-glitch-guards-and-float-rounding)
  - [\[1.1.3-dev7\] - 2026-07-12 - Dependencies and Formatting: PHACC Dependency Bump and Spelling Alignment](#113-dev7---2026-07-12---dependencies-and-formatting-phacc-dependency-bump-and-spelling-alignment)
  - [\[1.1.3-dev6\] - 2026-07-06 - CI and Workflows: Shared CI Workflow Bump](#113-dev6---2026-07-06---ci-and-workflows-shared-ci-workflow-bump)
  - [\[1.1.3-dev5\] - 2026-07-06 - Test Suite: 100% Test Coverage Restoration](#113-dev5---2026-07-06---test-suite-100-test-coverage-restoration)
  - [\[1.1.3-dev4\] - 2026-07-06 - Code Quality: Core Ruff Lint Rule Alignment](#113-dev4---2026-07-06---code-quality-core-ruff-lint-rule-alignment)
  - [\[1.1.3-dev3\] - 2026-07-06 - Quality Scale: IQS Static Check Addition and Tool Drift Auditor Update](#113-dev3---2026-07-06---quality-scale-iqs-static-check-addition-and-tool-drift-auditor-update)
  - [\[1.1.3-dev2\] - 2026-07-03 - Actions: Default SMS Target Selection for Single-Router Setups](#113-dev2---2026-07-03---actions-default-sms-target-selection-for-single-router-setups)
  - [\[1.1.3-dev1\] - 2026-07-03 - Documentation: Alignment with ZTE Integration Standards](#113-dev1---2026-07-03---documentation-alignment-with-zte-integration-standards)
  - [\[1.1.2\] - 2026-07-03 - Release: Refresh Now Button, Display Units, and Config Flow Hardening](#112---2026-07-03---release-refresh-now-button-display-units-and-config-flow-hardening)
  - [\[1.1.2-dev10\] - 2026-07-03 - Documentation: UI Screenshots and Sensor Counts](#112-dev10---2026-07-03---documentation-ui-screenshots-and-sensor-counts)
  - [\[1.1.2-dev9\] - 2026-07-03 - Tooling: Ruff Version Bump](#112-dev9---2026-07-03---tooling-ruff-version-bump)
  - [\[1.1.2-dev8\] - 2026-07-03 - Sensors: Disabled-by-Default Configuration on Three Sensors](#112-dev8---2026-07-03---sensors-disabled-by-default-configuration-on-three-sensors)
  - [\[1.1.2-dev7\] - 2026-07-02 - Coordinator: Explicit config\_entry Registration for Polling Controls](#112-dev7---2026-07-02---coordinator-explicit-config_entry-registration-for-polling-controls)
  - [\[1.1.2-dev6\] - 2026-07-02 - Sensors: Suggested Display Units and Precision on 23 Entities](#112-dev6---2026-07-02---sensors-suggested-display-units-and-precision-on-23-entities)
  - [\[1.1.2-dev5\] - 2026-07-02 - Controls and Security: Config-Flow Hardening and Refresh Now Button](#112-dev5---2026-07-02---controls-and-security-config-flow-hardening-and-refresh-now-button)
  - [\[1.1.2-dev4\] - 2026-06-18 - CI Infrastructure: Validation Tooling Upgrade and Dev-Workbench Migration](#112-dev4---2026-06-18---ci-infrastructure-validation-tooling-upgrade-and-dev-workbench-migration)
  - [\[1.1.2-dev2\] - 2026-06-11 - Validation Framework: Tooling Sync System and Environment Matrix](#112-dev2---2026-06-11---validation-framework-tooling-sync-system-and-environment-matrix)
  - [\[1.1.1\] - 2026-06-07 - Release: Startup Race Fixes, Session Management, and Timestamp Precision](#111---2026-06-07---release-startup-race-fixes-session-management-and-timestamp-precision)
  - [\[1.1.1-dev24\] - 2026-06-07 - Test Coverage: 100% Project Statement Coverage](#111-dev24---2026-06-07---test-coverage-100-project-statement-coverage)
  - [\[1.1.1-dev23\] - 2026-06-07 - Type System: ScannerEntity Import Placement and Core MyPy Alignment](#111-dev23---2026-06-07---type-system-scannerentity-import-placement-and-core-mypy-alignment)
  - [\[1.1.1-dev22\] - 2026-06-07 - Stability and Compatibility: Stdlib URL Normalization and Deprecation Update](#111-dev22---2026-06-07---stability-and-compatibility-stdlib-url-normalization-and-deprecation-update)
  - [\[1.1.1-dev21\] - 2026-06-02 - Session Management: Inactivity Reset and Exception Syntax Compatibility](#111-dev21---2026-06-02---session-management-inactivity-reset-and-exception-syntax-compatibility)
  - [\[1.1.1-dev20\] - 2026-05-25 - Entity Configuration: Long-Term Statistics Cleanup Across 32 Sensors](#111-dev20---2026-05-25---entity-configuration-long-term-statistics-cleanup-across-32-sensors)
  - [\[1.1.1-dev19\] - 2026-05-25 - Error Handling: Button Action Exception Raising](#111-dev19---2026-05-25---error-handling-button-action-exception-raising)
  - [\[1.1.1-dev18\] - 2026-05-25 - Documentation: Entity Documentation and IQS Matrix Alignment](#111-dev18---2026-05-25---documentation-entity-documentation-and-iqs-matrix-alignment)
  - [\[1.1.1-dev17\] - 2026-05-24 - Documentation: README Automations and Icons Alignment](#111-dev17---2026-05-24---documentation-readme-automations-and-icons-alignment)
  - [\[1.1.1-dev16\] - 2026-05-24 - Test Suite: 100% Coordinator Test Coverage](#111-dev16---2026-05-24---test-suite-100-coordinator-test-coverage)
  - [\[1.1.1-dev15\] - 2026-05-24 - Sensor Accuracy: Reboot Timestamp Latches and Divisor Correction](#111-dev15---2026-05-24---sensor-accuracy-reboot-timestamp-latches-and-divisor-correction)
  - [\[1.1.1-dev14\] - 2026-05-24 - Dependencies: Validation Toolchain Bumps](#111-dev14---2026-05-24---dependencies-validation-toolchain-bumps)
  - [\[1.1.1-dev12\] - 2026-05-11 - Code Quality: Fetch Timeout Constant and Platform Guard Hardening](#111-dev12---2026-05-11---code-quality-fetch-timeout-constant-and-platform-guard-hardening)
  - [\[1.1.1-dev11\] - 2026-05-11 - UI and Icons: Centralized icons.json Migration](#111-dev11---2026-05-11---ui-and-icons-centralized-iconsjson-migration)
  - [\[1.1.1-dev10\] - 2026-05-11 - Standards: Near-Platinum Quality Scale Tracking](#111-dev10---2026-05-11---standards-near-platinum-quality-scale-tracking)
  - [\[1.1.1-dev9\] - 2026-05-11 - UI and Icons: Dynamic and Range-Based Translation Icons](#111-dev9---2026-05-11---ui-and-icons-dynamic-and-range-based-translation-icons)
  - [\[1.1.1-dev8\] - 2026-05-02 - Tooling and Configuration: Devcontainer Mount Consolidation and MyPy Overrides](#111-dev8---2026-05-02---tooling-and-configuration-devcontainer-mount-consolidation-and-mypy-overrides)
  - [\[1.1.1-dev7\] - 2026-05-11 - Static Analysis: 33 Strict MyPy Errors and Platform Type Annotations](#111-dev7---2026-05-11---static-analysis-33-strict-mypy-errors-and-platform-type-annotations)
  - [\[1.1.1-dev6\] - 2026-05-11 - Static Analysis: Type Narrowing and Generic Annotation Fixes](#111-dev6---2026-05-11---static-analysis-type-narrowing-and-generic-annotation-fixes)
  - [\[1.1.1-dev5\] - 2026-05-10 - Configuration: Config Schema Declaration and Duplicate Unique ID Cleanup](#111-dev5---2026-05-10---configuration-config-schema-declaration-and-duplicate-unique-id-cleanup)
  - [\[1.1.1-dev4\] - 2026-05-10 - Static Analysis: 71 MyPy Type Annotation Corrections](#111-dev4---2026-05-10---static-analysis-71-mypy-type-annotation-corrections)
  - [\[1.1.1-dev3\] - 2026-05-10 - CI Workflows: Shared Reusable Validation Workflow Deployment](#111-dev3---2026-05-10---ci-workflows-shared-reusable-validation-workflow-deployment)
  - [\[1.1.1-dev1\] - 2026-05-07 - Documentation: README Description Alignment](#111-dev1---2026-05-07---documentation-readme-description-alignment)
  - [\[1.1.0\] - 2026-05-07 - Release: MAC-Based Unique IDs and Code Cleanup](#110---2026-05-07---release-mac-based-unique-ids-and-code-cleanup)
  - [\[1.1.0-rc2\] - 2026-05-07 - Documentation: Modern Action Syntax in Automations](#110-rc2---2026-05-07---documentation-modern-action-syntax-in-automations)
  - [\[1.1.0-rc1\] - 2026-05-07 - Quality Scale: Linting, Unit Tests, and Quality Scale Format](#110-rc1---2026-05-07---quality-scale-linting-unit-tests-and-quality-scale-format)
  - [\[1.1.0-dev2\] - 2026-05-07 - Test Suite: Diagnostics Platform Test Coverage](#110-dev2---2026-05-07---test-suite-diagnostics-platform-test-coverage)
  - [\[1.1.0-dev1\] - 2026-05-07 - Architecture: Entry ID Service Targeting and MAC Unique ID](#110-dev1---2026-05-07---architecture-entry-id-service-targeting-and-mac-unique-id)
  - [\[1.0.3-dev3\] - 2026-05-07 - Stability and Compatibility: Python 3.14 Syntax and Eleven Code-Review Fixes](#103-dev3---2026-05-07---stability-and-compatibility-python-314-syntax-and-eleven-code-review-fixes)
  - [\[1.0.3-dev2\] - 2026-05-07 - Integration Quality: Diagnostics, Reconfiguration, and Repairs](#103-dev2---2026-05-07---integration-quality-diagnostics-reconfiguration-and-repairs)
  - [\[1.0.3-dev1\] - 2026-05-07 - Standards: Quality Scale Tracking Baseline](#103-dev1---2026-05-07---standards-quality-scale-tracking-baseline)
  - [\[1.0.2\] - 2026-05-05 - Release: SMS Management Suite, WiFi Sub-Device, and Client Sensors](#102---2026-05-05---release-sms-management-suite-wifi-sub-device-and-client-sensors)
  - [\[1.0.2-dev4\] - 2026-05-05 - Device Organization: WiFi Sub-Device and H165-383 Hardware Fixes](#102-dev4---2026-05-05---device-organization-wifi-sub-device-and-h165-383-hardware-fixes)
  - [\[1.0.2-dev3\] - 2026-05-04 - Actions and Concurrency: SMS Service Expansion and API Lock](#102-dev3---2026-05-04---actions-and-concurrency-sms-service-expansion-and-api-lock)
  - [\[1.0.2-dev1\] - 2026-05-04 - Test Suite: 99.8% Comprehensive Statement Coverage](#102-dev1---2026-05-04---test-suite-998-comprehensive-statement-coverage)
  - [\[1.0.1\] - 2026-05-03 - Release: Helper Suite Test Coverage and Signal Parsing](#101---2026-05-03---release-helper-suite-test-coverage-and-signal-parsing)
  - [\[1.0.1-rc5\] - 2026-05-03 - Signal Diagnostics: Guard Bands on Frequency and Bandwidth Sensors](#101-rc5---2026-05-03---signal-diagnostics-guard-bands-on-frequency-and-bandwidth-sensors)
  - [\[1.0.1-rc4\] - 2026-05-03 - Documentation: Comprehensive Entity Manifest and Unit Synchronization](#101-rc4---2026-05-03---documentation-comprehensive-entity-manifest-and-unit-synchronization)
  - [\[1.0.1-rc3\] - 2026-05-03 - CI Configuration: Missing Dependencies and Coverage Scope Correction](#101-rc3---2026-05-03---ci-configuration-missing-dependencies-and-coverage-scope-correction)
  - [\[1.0.1-dev22\] - 2026-05-03 - Sensor Engine: IPv6 DNS and 5G Frequency Sensors](#101-dev22---2026-05-03---sensor-engine-ipv6-dns-and-5g-frequency-sensors)
  - [\[1.0.1-dev21\] - 2026-05-03 - Test Suite: Async Test Warnings and Context Manager Cleanup](#101-dev21---2026-05-03---test-suite-async-test-warnings-and-context-manager-cleanup)
  - [\[1.0.1-dev19\] - 2026-05-03 - Diagnostics: Three-Stage Best Connection Gate and Default Entities](#101-dev19---2026-05-03---diagnostics-three-stage-best-connection-gate-and-default-entities)
  - [\[1.0.1-dev18\] - 2026-05-03 - Signal Diagnostics: LTE Frequency Scaling and Bandwidth Parsing Corrections](#101-dev18---2026-05-03---signal-diagnostics-lte-frequency-scaling-and-bandwidth-parsing-corrections)
  - [\[1.0.1-dev16\] - 2026-05-03 - Signal Diagnostics: Multi-Valued String Metric Parsing](#101-dev16---2026-05-03---signal-diagnostics-multi-valued-string-metric-parsing)
  - [\[1.0.1-dev15\] - 2026-05-03 - SMS Management: Dynamic Box Selection and Entity Namespace Optimization](#101-dev15---2026-05-03---sms-management-dynamic-box-selection-and-entity-namespace-optimization)
  - [\[1.0.1-dev14\] - 2026-05-03 - Architecture: Runtime Data Migration and Singleton Action Registration](#101-dev14---2026-05-03---architecture-runtime-data-migration-and-singleton-action-registration)
  - [\[1.0.1-dev13\] - 2026-05-02 - Localization: Full Translation Coverage and Dynamic Translation Keys](#101-dev13---2026-05-02---localization-full-translation-coverage-and-dynamic-translation-keys)
  - [\[1.0.1-dev12\] - 2026-05-02 - Entity Hierarchy: Signal and SMS Category Optimization](#101-dev12---2026-05-02---entity-hierarchy-signal-and-sms-category-optimization)
  - [\[1.0.1-dev10\] - 2026-05-02 - Test Infrastructure: Windows Environment Event Loop Compatibility](#101-dev10---2026-05-02---test-infrastructure-windows-environment-event-loop-compatibility)
  - [\[1.0.1-dev9\] - 2026-05-02 - Entity Configuration: Long-Term Statistics State Classes and Network Mode Text](#101-dev9---2026-05-02---entity-configuration-long-term-statistics-state-classes-and-network-mode-text)
  - [\[1.0.1-dev8\] - 2026-05-02 - Session Management: Seamless Mid-Fetch Retry and Entity Icons Update](#101-dev8---2026-05-02---session-management-seamless-mid-fetch-retry-and-entity-icons-update)
  - [\[1.0.1-dev7\] - 2026-05-02 - Error Handling: Typed Session Exceptions and Critical Data Fast-Fail](#101-dev7---2026-05-02---error-handling-typed-session-exceptions-and-critical-data-fast-fail)
  - [\[1.0.1-dev6\] - 2026-05-02 - Architecture: Shared Device Info Helper and Security Hardening](#101-dev6---2026-05-02---architecture-shared-device-info-helper-and-security-hardening)
  - [\[1.0.1-dev5\] - 2026-05-02 - Test Suite: Reliability Test Suite and Diagnostic Traceback Validation](#101-dev5---2026-05-02---test-suite-reliability-test-suite-and-diagnostic-traceback-validation)
  - [\[1.0.1-dev4\] - 2026-05-02 - Coordinator Architecture: Critical Data Guard and Traceback Logging](#101-dev4---2026-05-02---coordinator-architecture-critical-data-guard-and-traceback-logging)
  - [\[1.0.1-dev3\] - 2026-05-02 - Entity Engine: Min/Max Guard Bands and SMS Parsing](#101-dev3---2026-05-02---entity-engine-minmax-guard-bands-and-sms-parsing)
  - [\[1.0.1-dev2\] - 2026-05-02 - Multi-Platform Engine: Eighty Sensor Descriptions and Six Platforms](#101-dev2---2026-05-02---multi-platform-engine-eighty-sensor-descriptions-and-six-platforms)
  - [\[1.0.1-dev1\] - 2026-05-02 - Core Architecture: DataUpdateCoordinator, API Wrapper, and Non-Blocking Startup](#101-dev1---2026-05-02---core-architecture-dataupdatecoordinator-api-wrapper-and-non-blocking-startup)
  - [\[1.0.0\] - 2026-05-02 - Release: Initial Baseline Project Structure](#100---2026-05-02---release-initial-baseline-project-structure)
  - [Document Audit Status](#document-audit-status)

---

## [1.2.5-dev1] - 2026-12-11 - Toolchain, CI, Compatibility & Documentation: Shared Sync, Pylint HA Checks, and HA 2026.12 Ledger

### Summary

After the `1.2.4` release, shared workbench tooling evolved through `dev-workbench` (`[v309]`–`[v346]`) and Home Assistant `2026.12` compatibility audits introduced new deprecations and documentation updates, leaving 16 uncommitted files in the working tree without a changelog record. This entry reconciles the synced CI workflows, Ruff/Pylint/schema validation configs, granular dependency bumps, `HAC-*` compatibility ledger updates, and refreshed README and roadmap documentation.

### Added

- **Pylint HA Core Validation (`.validate/pylint_ha.toml`, `.vscode/tasks.json`, `.validate/version_matrix.json`)**: Added shared `pylint-home-assistant` configuration and `Pylint: Check (Code)` / `Pylint: Check (Tests)` tasks synced from `dev-workbench` (`[v334]`).
- **Social Preview Asset (`.github/images/huawei_5g_social_preview.png`)**: Added repository social preview image.

### Changed

- **Validation Configs & Schemas (`.validate/pyproject_common.toml`, `.validate/ha_manifest_schema.json`, `.validate/schema_timestamp.txt`, `.vscode/tasks.json`)**: Synced unified validation tasks, bumped Ruff `required-version` to `>=0.17.6`, updated `ha_manifest_schema.json` `connectivity` guidance for HACS `#5705`, and bumped `schema_timestamp.txt` from `2026-11-13` to `2026-12-08`.

### Bumps

- **CI Bump**: Update shared workflows (`codeql.yml`, `release.yaml`, `validate.yaml`) from `v2.0.19` (`0c410f3`) to `v2.0.21` (`377ce91`).
- **Validate Bump**: Update `ruff` from `0.17.4` to `0.17.6` (`.pre-commit-config.yaml`, `.validate/pyproject_common.toml`, `.validate/requirements_test.txt`, `.validate/version_matrix.json`).
- **Validate Bump**: Update `zizmor` from `1.32.0` to `1.33.1` (`.pre-commit-config.yaml`, `.validate/version_matrix.json`).
- **Validate Bump**: Update `check-jsonschema` from `0.39.0` to `0.40.0` (`.validate/requirements_test.txt`, `.validate/version_matrix.json`).
- **Validate Bump**: Update `mutmut` from `3.8.1` to `3.10.0` (`.validate/requirements_test.txt`, `.validate/version_matrix.json`).
- **Validate Bump**: Update `hypothesis` from `6.170.15` to `6.173.0` (`.validate/requirements_test.txt`, `.validate/version_matrix.json`).
- **Validate Bump**: Add `asteroid` `4.3.4` (`.validate/version_matrix.json`).
- **Validate Bump**: Add `pylint` `4.1.5` (`.validate/version_matrix.json`).
- **Validate Bump**: Add `pylint-home-assistant` (`derived`, `.validate/version_matrix.json`).
- **Validate Bump**: Add `pylint-per-file-ignores` `4.0.0` (`.validate/version_matrix.json`).

### Documentation

- **HA 2026.12 Compatibility (`docs/ha_compatibility.md`)**: Updated `HAC-002` (`DeviceInfo` dict access deprecated `2026.12`, removal `2027.12`), added `HAC-020` (`UpdateFailedUnreachable`, queued in `log_an_outage_once_in_every_project.md`), and recorded ledger entries `v1.5.8`–`v1.5.11` (`tested against 2026.12.0`).
- **Project Cross-Links & Agent Guidance (`README.md`, `AGENTS.md`)**: Added the `Other Home Assistant Projects by PlayFaster` table and core integration link to `README.md`, added the `IQS and Pylint` reference to `AGENTS.md`, and updated `check_queue_format.py` path to `workbench/check_queue_format.py`.
- **Generated Roadmap (`docs/ROADMAP.md`)**: Regenerated `To Be Done`, `Maybe`, and `Router Ethernet mode support` entries from the task queues.

## [1.2.4] - 2026-11-16 - Release: Firmware Update & Network History, SMS Events, and Setup & Reboot Resilience

### Highlights

- **Firmware Update & Network History**: Remember the last 20 firmware versions and key network changes across restarts.
- **Incoming SMS Event Entity**: Trigger automations on new texts, even if Home Assistant was offline when they arrived.
- **Resilient Setup & Reboots**: Tolerates restricted router models and pauses cleanly during router reboots.
- **Bulk Entity Reset**: Enable or disable integration entities in bulk with a safe preview mode.

### Summary

- **Firmware & Network History**: Your router's software version, WAN IP, APN, Cell ID, and four other key values now keep a 20-entry history across restarts, so silent firmware updates and network changes are no longer lost.
- **Reliable SMS Automations**: A new Incoming SMS event entity fires for every new message — including texts that arrived while Home Assistant was stopped — and SMS deletion now verifies the message was actually removed.
- **Smoother Restarts & Router Reboots**: Uptime and reboot tracking survive Home Assistant restarts, Reboot and Reconnect buttons pause polling cleanly until the router comes back, and routers that block optional endpoints set up without errors.
- **Bulk Entity Control**: A new entity-reset action lets you enable or disable integration entities in one call, with preview mode on by default.
- **Minimum Version Update**: Now requires Home Assistant `2025.2.0` or newer (Python `3.13+`).

### Breaking

- **Minimum Home Assistant Version**: The minimum supported Home Assistant version is now `2025.2.0` (Python `3.13+`). Systems running earlier versions must update Home Assistant before installing this release.

### Added

- **Firmware Update & Network History**: The integration now saves the last 20 changes for Software Version (including `previous_version`, `last_changed`, and `history` attributes) along with WAN IP Address, APN, LTE Cell ID, Operator, Carrier Build, WAN IPv6 Address, and Primary DNS Server, plus a change-counter sensor for each (`Software Version Changes` enabled by default).
- **Incoming SMS Event Entity** *(extends SMS Monitoring, introduced in 1.2.0)*: Added an Incoming SMS `event` entity on the SMS device (`received` event with `phone`, `content`, `date`, and `index`) that also announces messages received while Home Assistant was stopped once it starts up again.
- **Bulk Entity Reset Action**: Added the `reset_entities` action so you can enable or disable integration entities in bulk, defaulting to preview mode before making changes (device trackers are left untouched).
- **Graceful Reboot & Reconnect Windows**: Pressing Reboot or Reconnect now opens a temporary outage window that pauses polling and shows a clear countdown (`router_restarting`, `router_reconnecting`) on other controls until the router responds again.
- **Fallback Setup for Restricted Routers**: Routers that refuse the primary device-info request now fall back automatically to basic device info during setup and polling so they still report their model and firmware version.
- **Mobile Connection Detail**: Added an `additional_state` attribute to the Mobile Connection sensor explaining non-connected states (`900`, `902`–`906`).

### Changed

- **Coexistence with Built-In Huawei Integration** *(refines Library Dependency Pinning, introduced in 1.0.1, updated in 1.2.0)*: Runs smoothly alongside Home Assistant's built-in Huawei integration without package conflicts or extra restart prompts (`huawei-lte-api >=1.11.0,<2.0.2`), while still supporting newer VoLTE and router diagnostics on older library versions.
- **Integration Health Diagnostics** *(enhances Integration Health Diagnostics, introduced in 1.2.0)*: `sensor.*_integration_health` now persists unsupported endpoints across restarts (`not_served`), tracks counter clock drift (`drift_rate_pct`, `drift_intervals`, `drift_measured_seconds`), and reports loaded library and coexistence status (`library_loaded`, `library_installed`, `core_huawei_lte_configured`).
- **Richer, Privacy-Safe Diagnostic Downloads** *(enhances Diagnostic Downloads, introduced in 1.1.0)*: Diagnostic downloads now include capability flags, unused payload keys, and per-endpoint HTTP status codes, while redacting phone numbers by format and blanking the operator APN (`ApnName`).
- **Home Assistant `2026.11` & HACS Metadata**: Updated sub-device linking for Home Assistant `2026.11` compatibility and added HACS category tags to `manifest.json`.

### Fixed

- **Uptime & Reboot Tracking Across Restarts** *(enhances Uptime & Reboot Tracking, introduced in 1.1.1, extended in 1.2.0)*: Persisted router uptime and connection timestamps across Home Assistant restarts so reboots occurring while Home Assistant is stopped are detected on startup.
- **Refused Endpoints, Lockouts & Transient Drops**: Stopped treating normal endpoint refusals as expired logins, separated router login lockouts from bad-password errors, logged out cleanly before session resets, and added single retries for dropped reads and session-refused writes.
- **DST-Safe SMS Detection & Verified Deletes**: Matched new SMS messages by index and content instead of local date strings (so daylight-saving clock changes never hide a message), and confirmed `delete_sms` / `delete_all_sms` against the inbox before reporting success.
- **Signal, WiFi, SIM & Network Mode Edge Cases**: Parsed comparison-prefixed signal values (such as `>=-51dBm`) to their boundary value, prevented errors on unexpected WiFi SSID formats or routers without a SIM card, and displayed unlisted router network modes cleanly in the Network Mode selector (`network_mode_not_listed`).

### Under the hood

- **Test Suite & Coverage**: Expanded to `1,580` tests maintaining `100.00%` statement and branch coverage, running on `pytest-homeassistant` against Home Assistant `2026.11.1`.
- **Static Quality & Complexity**: Enforced strict `Mypy` across all 20 source files, resolved all Ruff `PLC0415` top-level import rules, and kept McCabe complexity at or below `16`.
- **Device & Documentation Alignment**: Recorded H165-383 web-interface mining in `docs/huawei_how_to_access.md`, created `docs/CAPABILITIES.md`, and updated `README.md` for Home Assistant `2026.11+` Marketplace installation.

## [1.2.4-dev19] - 2026-11-16 - Public Release Notes, Capabilities Dossier, and Sensor Review Reconciliation

### Summary

Prepared the `v1.2.4` public release documentation: collapsed `1.2.3-dev1` through `1.2.4-dev18` into `CHANGELOG.md`, updated `docs/CAPABILITIES.md` to `v1.2.4`, reconciled live `Huawei 5G` entities and services via `sensor_review.md`, and cleared `docs/ROADMAP.md` drift.

### Documentation

- **Public Changelog (`CHANGELOG.md`)**: Added the `[1.2.4]` user-facing release entry covering all `1.2.3` (pre-release) and `1.2.4-dev*` changes and synchronized the Table of Contents.
- **Capabilities Dossier (`docs/CAPABILITIES.md`)**: Audited incrementally from `v1.2.3` to `v1.2.4` (`Current Through: v1.2.4`, `Status: Active`) and corrected four `sensor.<name>_integration_health` references to `binary_sensor.<name>_integration_health`.
- **Entity & Service Inventory (`docs/all_sensors.md`, `README.md`)**: Added the `## Services (6 Actions)` table and three disabled-sensor unknown-state notes in `docs/all_sensors.md`; updated `README.md` `Actions` count (`5` → `6`) and removed the stale VoLTE/Router Diagnostics `unknown` coexistence note.
- **Roadmap Parity (`docs/ROADMAP.md`)**: Regenerated `docs/ROADMAP.md` from task queues via `workbench/generate_roadmap.py`.

### Verified

- **Live Sensor Review (`ha_sensor_review_20261116_1857.md`)**: Audited `Huawei 5G` (`01KWM3HPXVACX3S0E4BNJZBGSR`) via `Via_HAB`: `172` live entities (`168` fixed + `4` `device_tracker`s), `6` services, `172/172` `about` notes matching `docs/about_attribute_list.md`, and `76/76` guard bands matching `docs/value_min_max.md`. `check_sensor_manifest.py` confirmed `[OK] No entity changes detected (Code and baseline in sync)`.

## [1.2.4-dev18] - 2026-11-16 - Documentation: Marketplace README Structure and Verified 2026.11 Steps

### Summary

Refined the Home Assistant `2026.11` Marketplace sections in `README.md` (following `1.2.4-dev15`) after auditing against HA `2026.11.1` source and live Marketplace documentation, separating Marketplace (`2026.11+`) and HACS (`< 2026.11`) instructions into distinct sub-lists.

### Documentation

- **Marketplace Custom Badge Link**: Updated the `Marketplace Custom` shield badge in `README.md` to link to `https://www.home-assistant.io/integrations/marketplace/#custom-repositories` instead of the HACS custom-repositories FAQ.
- **Split Marketplace and HACS Sub-Lists**: Replaced inline `(or HACS on HA < 2026.11)` phrasing in `README.md` Install, Updating, and Uninstall sections with separate `Marketplace (Home Assistant 2026.11+)` and `HACS (Home Assistant < 2026.11)` sub-lists under each shared section.
- **Verified 2026.11+ UI and Lifecycle Steps**: Updated Marketplace steps in `README.md` to use **Add from link** (with GitHub device sign-in), **Install** (preserving the shortcut-badge install step), immediate setup or **Settings > System > Repairs** on fresh install, **Settings > Updates** with a 48-hour GitHub-connected check note, and **Uninstall** (including the configured-integration dialog), while keeping **Custom repositories**, **Download**, **Restart**, and **Remove** under HACS (`< 2026.11`).

## [1.2.4-dev17] - 2026-11-16 - Update Shared CI

### Bumps

- **Shared CI**: Bump `.github` Shared CI Validation via SHA from v2.0.18 to v2.0.19
  - Updates `zizmor`, `ruff`, `codeql` and ruff config

## [1.2.4-dev16] - 2026-11-15 - Manifest, Lint & Diagnostics: HACS Categories, Ruff PLC0415 Resolution, and Per-Endpoint HTTP Statuses

### Summary

Added `categories` to `manifest.json` (`C-041`), resolved all 12 Ruff `PLC0415` findings (`9` moved to module scope, `3` circular imports in `observations.py` kept with `# noqa: PLC0415` and allow-listed), and added per-endpoint `http_statuses` capture in `endpoint_outcomes` / diagnostics alongside a `huawei-lte-api` empty-body 503 contract test.

### Added

- **Manifest Categories (`C-041`)**: Added `"categories"` (`computers_network.routers_network`, `presence_location.network_presence`, `messaging_notifications.email_sms_calls`) to `custom_components/huawei_router_5g/manifest.json` while keeping `"version": "1.2.4"`.
- **Per-Endpoint HTTP Statuses**: Added `_record_response_status` hook on `conn.requests_session.hooks["response"]` in `HuaweiRouter5GAPI._create_connection_sync`, cleared at the start of `_fetch_all` and consumed on record in `_record_endpoint` to publish `http_statuses` for post-login reads without polluting `_read_premise` or `skipped` endpoints.

### Changed

- **Ruff `PLC0415` Resolution**: Moved 9 non-circular imports to module top level (`__init__.py`, `api.py`, `reset_entities.py`, `diagnostics.py`, `scripts/diag_check.py`) preserving `C-036` script import order and `tests/test_diagnostics_artefact.py` patch targets; kept 3 circular imports in `observations.py` with `# noqa: PLC0415` and documented them in `tests/test_entity_hygiene.py` `ALLOWED_SUPPRESSIONS`.

### Tests

- **Library Contract & Diagnostics Tests**: Added `test_session_get_empty_body_503_returns_empty_dict` in `tests/test_library_contract.py` (verified to fail with `HTTPError 503` when `Session.get` calls `raise_for_status()`) and 3 `http_statuses` poll/reset/isolation tests in `tests/test_api.py`.

## [1.2.4-dev15] - 2026-11-15 - Tooling & Documentation: Ruff PLC0415 Sync, Schema Validation, and Marketplace README

### Summary

Synced shared Ruff `PLC0415` enforcement, JSON/manifest schema validation updates, and `AGENTS.md` guard-table parity from `dev-workbench` (`v309`, `v310`, `v312`, `v316`), and updated documentation for Home Assistant 2026.11 Marketplace terminology and `HAC-002` completion.

### Changed

- **Ruff Configuration Sync**: Enforced `PLC0415` outside `tests/` in `.validate/pyproject_common.toml`, added `required-version = ">=0.17.4"`, `known-third-party = ["hassfest"]`, and `extend-exclude`, and added `PLC0415` plus HA Core path entries to `per-file-ignores` in `pyproject.toml` (`dev-workbench` `v310`).
- **Validation Schemas**: Updated `.validate/ha_manifest_schema.json`, set `additionalProperties: false` in `.validate/hacs_schema.json`, and bumped `.validate/schema_timestamp.txt` from `2026-09-23` to `2026-11-13` (`dev-workbench` `v312`).
- **JSON Validation Task**: Updated `JSON: Verify All Files` in `.vscode/tasks.json` to run `jq empty` syntax checks across all JSON files and `check-jsonschema --check-metaschema` on `.validate/*_schema.json` (`dev-workbench` `v316`).

### Documentation

- **Marketplace & HACS Instructions**: Updated badges and Install, Updating, and Uninstall sections in `README.md` to cover Home Assistant 2026.11+ **Settings > Marketplace** alongside HACS.
- **Guard-Test Parity**: Added the `test_deprecated_device_registry_surfaces_only_in_compat` row to `AGENTS.md` (`dev-workbench` `v309`) and its rationale to `docs/test_guards.md`.
- **Compatibility Audit**: Recorded `v1.5.4` (2026-11-13 pytest coverage on HA 2026.11.1) and `v1.5.5` (`HAC-002` marked Done) in `docs/ha_compatibility.md`.

### Records

- **Complexity Report**: Refreshed `docs/project_complexity.md` for `1.2.4-dev14` (`972.63s` full pytest duration).

## [1.2.4-dev14] - 2026-11-13 - Tooling & CI: Ruff Bump and Validation Suite Task Alignment

### Summary

Updated `ruff` to `0.17.4`, synced the devcontainer validation suite task alignment from `dev-workbench` `v306`, and refreshed `docs/project_complexity.md`.

### Bumps

- **Validate Bump**: Update `ruff` from `0.17.3` to `0.17.4` in `.pre-commit-config.yaml`, `.validate/requirements_test.txt`, and `.validate/version_matrix.json`.

### Changed

- **VS Code Tasks (`.vscode/tasks.json`)**: Synced from `dev-workbench` `v306` (`Align host and devcontainer validation suite names by role`): `Fix All Fast` adds ten fast checks after its fixers; `Validate Docs` replaced by `Validate Fast (Docs & Style)` with `Show: Results Summary (Validate Fast)`; `Zizmor: Fix (Safe Auto-Fix)` runs with `--pedantic`.
- **Complexity Scorecard (`docs/project_complexity.md`)**: Refreshed measurement timestamp (`2026-11-13T13:58:25Z`), dev version (`1.2.4-dev13`), and pytest duration (`377.53s`) from the `dev-workbench` `v306` timing run.

## [1.2.4-dev13] - 2026-11-10 CI Bump zizmor

### Bumps

- **Validate Bump**: Update `zizmor` from 1.31.1 to 1.32.0

## [1.2.4-dev12] - 2026-11-09 - Test Harness: pytest-homeassistant 2026.11.1 on HA 2026.11.1; 1575 Tests at 100% Coverage

### Summary

The test suite runs on `pytest-homeassistant` (PytestHA), the harness published from home-assistant/core, in place of `pytest-homeassistant-custom-component` (PHACC), whose last release pins HA 2026.10.4 and cannot be imported on HA 2026.11. Verified in the rebuilt `ha-dev-base:latest` devcontainer under the cross-project item `per_project_pytest_passing_on_pyha_in_its_own_devcontainer.md`.

### Bumps

- **Shared CI**: Bump `.github` Shared CI Validation via SHA from v2.0.17 to v2.0.18

### Changed

- **Test Harness (`tests/`)**: imports renamed from `pytest_homeassistant_custom_component` to `pytest_homeassistant` in ten test files (commits `v1.2.4-dev10` and `v1.2.4-dev11`); `tests/transport.py` names the new harness; the `_enable_custom_integrations` wrapper in `tests/conftest.py` is kept and its docstring states that it gives every test a live `hass`.
- **Synced Test Configuration (`pyproject.toml`, `.validate/requirements_test.txt`)**: pytest settings `asyncio_default_fixture_loop_scope = "function"` and `addopts = "-p no:respx -p hypothesis"`; requirements list `pytest-homeassistant` unversioned, so CI tests the HA that harness release pins.
- **HA Compatibility (`docs/ha_compatibility.md`)**: Tested against 2026.11.1 with `pytest-homeassistant` 2026.11.1.

### Verified

- **Coverage (`.reports/pytest_coverage.txt`, 2026-11-09 22:45)**: 1575 passed, 0 warnings, `TOTAL 3656 0 948 0 100%`; `plugins: homeassistant-2026.11.1`, `Home Assistant under test: 2026.11.1`.
- **Fix and Validate All (`.reports/summary_fix_and_validate.txt`, 2026-11-09 22:46)**: no failed step.
- **Suppressions**: no `noqa`, `pragma: no cover`, `type: ignore` or warning filter added or removed under `custom_components/` or `tests/` since `v1.2.4-dev10`.
- **Repository writes**: nothing under `tests/testing_config`.
- **Mismatch tolerance**: harness 2026.11.0 with HA 2026.11.1 also gave 1575 passed at 100% (dev-workbench task `pyha_ha_mismatch_tests_needing_ha_2026_11_1_or_later.md`, T1).

---

## [1.2.4-dev9] - 2026-10-25 - Access Reference and Task Queue: H165-383 Web Interface Mining Recorded; Status Codes Decoded; Follow-on Sensor Tasks Raised

### Summary

Documentation and task queue only, with test data changes in two test files. No integration code change. The H165-383 web interface mining of 2026-10-24 and 2026-10-25 is recorded in the access reference: reads that need a POST or a query parameter, reads to avoid, the cause of the false `100003` results in a bulk sweep, and status codes decoded from the web interface's own code. A review of the mined data elements decided which become entities; three tasks are raised for them and thirteen existing tasks take the findings.

### Bumps

- **Validate Bump**: Update `zizmor` from 1.30.1 to 1.31.1

### Added

- **Reads that need a POST or a parameter**: `docs/huawei_how_to_access.md` gains a section for the library read methods that use POST (`device/vendorname`, the phone book and SMS lists) and the query forms `system/onlinestate?devid=all` and `staticroute/ipv6linkaddr?ifname=br0`.
- **Reads to avoid**: the five `sim/*` paths (`sim-info`, `sim-mode`, `skytone-esim-service`, `down-profile`, `esim-profiles`) stall until the request timeout on the H165-383 and are followed by false `100003` results; recorded with the measurement.
- **Status codes decoded from the web interface**: a table of field values mapped from the interface's page code: `cradle/status-info` `connectstatus` and `connectionmode`; `pin/status` `SimState` and `PinOptState`; `SimLockEnable` as the operator SIM lock; `monitoring/check-notifications` `OnlineUpdateStatus`; `security/nat` `NATType`, a setting; `security/bridgemode`; `system/onlinestate` `UpdateState`; `voice/sipaccount` `registerstatus`; `dialup/connection` `MaxIdelTime` and `pdp_always_on`; and the `system/topology` mesh satellite condition.
- **Client lists and per-client fields**: `docs/huawei_how_to_access.md` records the fields of `lan/HostInfo`, `wlan/host-list` and `system/HostInfo` on the H165-383, which list carries Wi-Fi band, that hardware identity fields are empty, how `LeaseTime` and `AssociatedTime` move, and the `system/topology` layout.
- **WAN status and configuration**: `cradle/status-info`, `staticroute/wanpath` and `cradle/basic-info` fields and readings, and nine dual-WAN paths not present on the H165-383.
- **Data-limit cut-off fields**: `turnoffdataenable`, `turnoffdataswitch`, `turnoffdataflag` and `DataLimitAwoke` stayed `0` with the limit set below usage; recorded with the measurement.
- **Library 1.11.0 coverage**: the access reference lists the 1.11.0 methods for the paths reviewed, and `system/onlinestate` as a plain GET returning an object where the library's `devid=all` form returns an array.
- **Voice reads**: `voice.sipaccount()` fields extended with `registerstatus`, `directorynumber` and `username`; `voice.sipadvance()` added; the redaction note records that `TO_REDACT` matches keys exactly.
- **Tasks raised**: `add_additional_sensors.md` (firmware update status, the SIM Locked description, client tracker `link_speed`, `wifi_band` and `router` attributes, no new reads); `add_sensors_complex_direct_read.md` (SIM state, PIN and PUK attempts and SIM problem attributes, bridge mode, DMZ, NAT mode, last firmware update, five new reads); `add_a_voip_sub_device.md` (a Voice sub-device with SIP registration, VoIP enabled, line and provider details and call waiting, and diagnostics redaction of the voice account fields). Each carries an owner-approved specification of sub-device, category, default, type, guard band and long-term statistics for every entity.

### Changed

- **False `100003` in a bulk sweep**: the access reference records the cause as the `sim/*` stalls, not request spacing; spacings of 0, 50 and 150 ms produced no false refusal on the H165-383.
- **Undecodable status codes**: `SimState` and `OnlineUpdateStatus` leave the list of undecodable codes, now decoded.
- **`docs/DEVELOPMENT.md`**: the network mode section records that the mode write sends no `networkOption`, the 5G Mode field; a bullet records that polling is paused before any probe session on the router.
- **Example values**: example values in `docs/best_connection_logic.md`, `docs/DEVELOPMENT.md` and two test files aligned with `example_values.md`.
- **Tasks updated with the mining findings**: `5g_mode_select_and_read_back_sensor.md` (sensor first, select after an attended write test), `router_ethernet_mode_support.md` (`cradle/status-info` and `staticroute/wanpath` as the mode source), `mine_the_whole_web_interface.md` (partially complete; ten paths for the diagnostics probe set), `neighbor_cells_sensor.md` (Secondary Cells added), `guest_wifi_ssid_write_validation.md`, `separate_2_4ghz_and_5ghz_wifi_switches.md`, `wlan_band_locking_write_capability.md`, `poll_only_what_an_enabled_entity_reads.md`, `per_model_entity_defaults.md`, `b315_checks_deferred_from_1_2_4_dev1.md`, `new_device_alert.md`, `retire_long_unseen_device_trackers.md` and `device_tracker_naming.md`.
- **`docs/ROADMAP.md`**: the 5G Mode entry regenerated from its task.
- **Data-element notes reorganized**: `.notes/info/huawei_data_elements/` now holds one current register, `available_not_used.md`, of every element the H165-383 answers with and no entity reads, with its read class and decision; the upstream submission and drafts under `upstream/`; and the earlier records under dated `history/` folders, each with a banner stating whether it is history or superseded and where the current facts are. `info/extra_fields/` moved under `history/2026-08_extra_fields/` and `history/2026-05_frequency_bandwidth/`. Links in the docs, tasks and plans follow the new paths.
- **Queue refinement, 2026-10-25 and 2026-10-26**: the three new sensor tasks and the upstream submissions task refined for the first time, and the updated tasks re-refined; each new entity now carries a specification of sub-device, category, default, type, guard band and long-term statistics. Decoded status fields use an enum of the router's own names with an `unrecognized` state and the raw value in an unrecorded `status_code` attribute. Six connection entities (Mobile data, Network mode, APN, APN profile, APN changes, Cell changes) are planned to move from the System to the Signal sub-device, as in `zte_router_5g`, with entity IDs unchanged. `upstream_huawei_api_submissions_for_api_improvement.md` gains a fourth submission: enums for status codes the library returns undecoded.
- **5G Mode measured**: an owner-assisted trial on the H165-383 recorded `NetworkMode` and `networkOption` for each setting of the router's two dropdowns, the 5G only code `08`, the stale `networkOption` under 4G only, and the connection interruptions, in `docs/huawei_how_to_access.md`.
- **Decodes corrected from the router's page code**: `SimState` gains `240` and `256` is a SIM failure, not no SIM; the neighbor and secondary cell record fields are confirmed and named from the router's `cellinformation` page.
- **Measurements register**: moved to `.notes/info/router_measurements/`, retitled, the 2026-10-24 and 2026-10-25 measurements recorded `DONE`, and five wanted measurements added.

### Tests

- **Changed**: `tests/test_binary_sensor.py` and `tests/test_mutation_gaps.py` use example band values; the expected value in the mutation test follows. Both files pass.

### Notes

- **Known**: most decoded codes have been observed in one state only on the H165-383; the other states rest on the web interface code.

## [1.2.4-dev8] - 2026-10-24 - Compatibility, SMS and Diagnostics: basic-information Fallback; Incoming SMS Event Entity; SMS While Stopped Announced; Leak Check Holds Router Values

### Summary

Built from plan `v124_dev8_plan.md`. A router that refuses `device/information` now sets up and polls from `device/basic-information`. Incoming SMS gains an event entity, and a message received while Home Assistant was stopped is announced once after the start. Signal values with a comparison prefix before a `dB` or `dBm` unit parse to their edge, and a non-list `Ssid` no longer raises. The diagnostics leak check searches the router's own identifying values, which found the operator APN published in full, now redacted. Device links are built for the Home Assistant 2026.11 `DeviceInfo` dataclass, and a test guards device-registry lookups through `_compat`.

### Added

- **Incoming SMS event entity**: `event.py` adds one entity per entry on the SMS device, event type `received`, with the bus event's `phone`, `content`, `date` and `index`; the sender and text are excluded from the recorder. The `huawei_router_5g_sms_received` bus event is unchanged.
- **SMS received while Home Assistant was stopped**: the seen message identities persist in the observed store, so the first poll after a start announces a message that arrived during the stop, once. Identities are an HMAC of sender and text under a per-install secret; the record holds no number or text and is capped at 200.
- **`device/basic-information` fallback**: where `device_information` has never answered on the entry, or is refused on the first read after a login, the poll reads `device/basic-information` for the device name and any software version, and setup names the entry from it. `125002` and `125003` stay session expiries. Whether `device_information` has answered is persisted.
- **Leak check holds the router's values**: `scripts/diag_check.py` searches the download for the router's IMEI, IMSI, ICCID, MSISDN, serial, MACs, WAN addresses, operator, PLMN, cell and eNodeB IDs, APNs and SSIDs as whole words in any case, keys included, and reports category and masked path, never the value.
- **Registry guard test**: `tests/test_entity_hygiene.py` fails when a deprecated device-registry surface is used outside `_compat.py` (chore C-038).

### Changed

- **Device links for HA 2026.11**: `build_device_info` passes the parent link to the `DeviceInfo` constructor instead of adding it with `.update()`.
- **Prefixed signal values**: `>=-51dBm`, `&lt;-20dB` and `&gt;=30dB` read as their edge; any other prefixed value still reads unknown.
- **Non-list `Ssid`**: a string or `None` `Ssids.Ssid` reads unknown on the WiFi switches and sensors, and the guest write reports no guest SSID.
- **Example values**: example values in code, tests and two tracked notes aligned with `example_values.md`.
- **README entity counts**: the total reads 168 entities, the System row 56 with 41 sensors, and the SMS row 19 with the Incoming SMS event entity, matching `docs/all_sensors.md`.

### Fixed

- **Operator APN in the diagnostics download**: `ApnName` in `dial_up_profiles` was published in full; it is now blanked with the other carrier identity. Found by the extended leak check on the H165-383.
- **IPv4 at the end of a sentence**: an address followed by a full stop is now tokenized in the download.

### Tests

- **New**: `tests/test_event.py`, `tests/test_sms_events.py`, fallback cases in `tests/test_refused_endpoint.py`, and cases in the helper, switch, binary-sensor, API, config-flow, poll-path, diagnostics and diag-check tests. Ten existing tests now model a router that has answered `device_information`.

### Verified

- **Live on the H165-383**: SMS sent by the ZTE integration while Huawei polling was paused, then a restart: announced once, event entity triggered once with one logbook line, nothing identifying recorded or stored. After the final restart all five sub-devices link to the System device. `Hardware: Check Diagnostics Download` PASSED 39/39.

### Notes

- **Defects found during the build**: the operator APN leak above; the first fallback rule treated `125002` and `125003` on a fresh session as a refusal, which removed the auth repair for a session that cannot be held, corrected before release; a test-only store save failed silently on a mocked flag, corrected in the test.
- **Known**: no router held refuses `device/information`, so the fallback is verified on the fake transport only.
- **Known, CI mypy**: the GitHub mypy job fails on this build with three errors, while local `Mypy: Strict Check` passes. CI checks against HA 2026.10.2, the latest release; local mypy resolves HA through `mypy_path = "/ha_core"`, the HA dev tree at 2026.11.0.dev0. `helpers.py:409` and `:417` come from the `**link` spread into `DeviceInfo`, a `TypedDict` on 2026.10.2 and a dataclass on 2026.11. `device_tracker.py:6`, failing since 1.2.4-dev7, comes from `ScannerEntity` lacking an explicit export on 2026.10.2. No code change: the code is correct at runtime on 2026.10.2, type-checks on 2026.11, and a precise return type for `via_device_link` failed on both trees. The job is expected to pass once HA 2026.11 is the latest release. Plan `v124_dev8_plan.md` F1.

## [1.2.4-dev7] - 2026-10-23 - Access Reference and Task Queue: Radio, Band and Guest WiFi Fields Measured; Queue Refined; Defensive-Behavior Audit Closed

### Summary

No integration code changed. `docs/huawei_how_to_access.md` gained two sections of WiFi fields measured on the H165-383 dev unit on 2026-10-23, with the owner changing each setting in the router's web interface between read-only reads: radio-to-band mapping, the "5 GHz preferred" and MLO toggles, and the guest network's state, duration, security and time remaining. The task queue was refined end to end by `queue_refine.md` (first run, `INCLUDE_PARKED=yes`, 2026-10-22 to 2026-10-23), and a defensive-behavior audit against core `huawei_lte`, two forks and `huawei-lte-api` was run and closed. This entry links those access-reference sections to the reads and decisions behind them.

### Bumps

- **Validate Bump**: Update `ruff` from 0.17.0 to 0.17.1

### Documentation

- **`docs/huawei_how_to_access.md`, section "Radios, bands and the combine toggles" (new)**:
  - `wlan/status-switch-settings` `Radio.1.` is 2.4 GHz and `Radio.2.` is 5 GHz; neither WLAN block names a band, so the mapping comes from reads before and after the owner switched each band in the web interface.
  - `wlan/wlandbho` `DbhoEnable` is the web interface's "5 GHz preferred" combine toggle (`False` off, `True` on), also present in `wlan/multi-basic-settings`; with it on, both radios read `wifienable` `1`. `MloEnable` is "Wi-Fi band aggregation (MLO)".
  - `wifi_feature_switch` `dbhoswitchshow` reads `1`; the library 1.11.0 and 2.0.1 reads both blocks and has no setter for either.
  - Separate mode renames the 5 GHz network with `wifi5gnamepostfix` (`_5G`); turning a band off in the web interface sets every SSID under it to `WifiEnable` `0`, and turning it on restores each; `currenttotalwifiuser` went from 128 to 64 with one radio off.
  - Still unmeasured: which block accepts a `DbhoEnable` write, and whether a write to one radio leaves the other unchanged.
- **`docs/huawei_how_to_access.md`, section "Guest WiFi state and settings" (new)**:
  - Guest network on `Radio.1.Ssid.3.` only; on or off from that SSID's `WifiEnable`.
  - Duration `wifiguestofftime`, written to every SSID: `4` (4 hours, default), `24` (1 day), `0` (unlimited).
  - Security from the guest `WifiAuthmode`: `OPEN` with `WifiBasicencryptionmodes` `NONE`, or `WPA/WPA2-PSK` with `WifiWpaencryptionmodes` `MIX`.
  - Time remaining `wlan/guesttime-setting` `remaintime` in seconds: `86244`, then `86163` 81 s later with a 1-day duration; `0` with an unlimited duration and with guest off. `isvalidtime` `1` and `extendtime` `30` in every state read, meanings not established.
  - The router stores the guest choice and settings: with the 2.4 GHz band off the guest SSID reads `WifiEnable` `0` whatever the choice, and the band's return restores it; guest off survived a band cycle.
  - Password fields (`WifiWpapsk`, `MixWifiWpapsk`, WEP keys) read `null`.
  - The 2026-10-10 sweep's `100003` for `wlan/guesttime-setting` and `time/timeout` recorded as false refusals: both answer when read alone.
  - Still unmeasured: whether a duration or security write through the guest write path holds.
- **`docs/huawei_how_to_access.md`, "Readable, reviewed, not adopted" row for `wlan.wlandbho`**: corrected from "band steering" to the two toggles above.

### Verified

- **Read-only reads on the H165-383 dev unit, 2026-10-23**, through `huawei-lte-api` 2.0.1 in `huawei-5g-dev-ha`, SSID names and BSSIDs masked in the saved reads:
  - `wlan/status-switch-settings`, `wlan/multi-basic-settings`, `wlan/wlandbho`, `wlan/wifi-feature-switch` and `monitoring/status` WiFi fields, read after each owner change in the web interface.
  - `wlan/guesttime-setting`, read with guest on at 1 day (twice, 81 s apart), at unlimited, and with guest off.
  - The 76 endpoints answering in the 2026-10-10 sweep, read twice 60 s apart, finding no countdown among them.
- **Other measurements**: `parse_signal_value` run on `>=-51dBm`, `&lt;-20dB` and `&gt;=30dB` returned `None` for each; `SENSOR_TYPES` holds 132 sensor descriptions, 35 off by default.

### Records

- **Task queue, first `queue_refine.md` run (34 items including two raised after it)**: every open task carries Size, Priority, `Depends on:` and a claims table; `--unplanned huawei` reports no non-Ready items. Summary in `tasks/README.md` versions 1.44.0 and 1.45.0.
- **Rewritten from measured or read evidence**: `separate_2_4ghz_and_5ghz_wifi_switches.md` (band and combine switches, from the radio reads); `guest_wifi_ssid_write_validation.md` (Guest WiFi settings read sensors and a write examination, from the guest reads); `device_tracker_naming.md` (trackers attach to another integration's device where one exists, "via" naming, from HA 2026.10.2 `ScannerEntity` and entity-registry source); `per_model_entity_defaults.md` (aligned with `zte_router_5g`'s overlay and evidence approach); `b315_checks_deferred_from_1_2_4_dev1.md` (one B315s-22 session in 4G and Ethernet mode); `router_ethernet_mode_support.md` (blocked on H165-383 and B315s-22 Ethernet-mode downloads); `wlan_band_locking_write_capability.md` (cellular band locking, parked; effect of a narrower `LTEBand` mask unmeasured).
- **Raised**: `mine_the_whole_web_interface.md`, `device_basic_information_fallback.md`, `parse_signal_value_accepting_comparison_prefixes.md`, `tolerating_a_non_list_ssid.md`; cross-project `device_info_dataclass_2026_11.md`.
- **Declined, moved to `tasks/declined/`**: `delete_all_sms_button.md`; `variant_api_paths_for_other_models.md` (no Huawei project uses path variants).
- **Closed, moved to `tasks/closed/`**: `audit_defensive_behavior_against_core_and_forks.md`, results in `info/other_huawei_projects/core_huawei_lte_behavior_comparison.md` §8 (version 1.3.0).
- **Findings register**: `FIND-HRM-014` (SMS content as UCS-2 hex, deferred, model unknown) and `FIND-HRM-015` (unauthenticated mode, declined).
- **Cross-project decisions**: `huawei_router_5g` cells set `N/A` in `custom_trigger_options.md` (event entities instead, no floor rise) and `setup_cleanup_options.md` (moved to `opt_out_of_client_tracking_at_setup.md`); `sms_notify_entity.md` recipients as config subentries, with the floor rise from 2025.2.0 to 2025.3.0 decided for Huawei and ZTE.

## [1.2.4-dev6] - 2026-10-22 - CI Bump ruff PHACC

### Bumps

- **Validate Bump**: Update `ruff` from 0.16.10 to 0.17.0
- **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.372 to 0.13.373

## [1.2.4-dev5] - 2026-10-17 - Roadmap & Tasks: Task Queue Single Source Migration and Roadmap Generation

### Summary

Fifth build of 1.2.4, implementing Item I6 of `roadmap_tasks_migration_plus_generator_20261016.md`. Migrated `ha-huawei-router-5g-monitor` as the reference project for the roadmap-tasks architecture. Every open roadmap item now lives as an engineering task carrying a user-language title, `Roadmap:` group metadata, and `Summary:` line in `tasks/`. Declined items are archived in `tasks/declined/` with explicit decline stamps. Cross-project references in `findings_register.md` and `zte_techniques_review.md` are repointed to canonical tasks. `docs/ROADMAP.md` is regenerated directly from task queues via `.workbench/generate_roadmap.py`.

### Added

- **Roadmap Tasks**:
  - `tasks/router_ethernet_mode_support.md` (`Roadmap: To Be Done`): Behavior when uplink is WAN Ethernet port with no cellular connection (rung 3 of polling ladder).
  - `tasks/5g_mode_select_and_read_back_sensor.md` (`Roadmap: Maybe`): SA+NSA, NSA, and SA mode select entity and read-back sensor.
  - `tasks/https_routers_with_a_self_signed_certificate.md` (`Roadmap: Maybe`): HTTPS connectivity option with configurable certificate verification.
  - `tasks/new_device_alert.md` (`Roadmap: Maybe`): Security alert notification when an unrecognized client MAC joins the network.
  - `tasks/opt_out_of_client_tracking_at_setup.md` (`Roadmap: Maybe`): Setup-time and configuration toggle to disable the Clients entity group for privacy and unbounded tracker prevention.
  - `tasks/retire_long_unseen_device_trackers.md` (`Roadmap: Maybe`): Service and threshold to transition stale client trackers to unavailable.
  - `tasks/separate_2_4ghz_and_5ghz_wifi_switches.md` (`Roadmap: Maybe`): Per-band WiFi radio switch controls and combine-bands toggle.
  - `tasks/wlan_band_locking_write_capability.md` (`Roadmap: Blocked`): Manual 5G/LTE band locking controls, blocked on physical hardware safety validation.
  - `tasks/guest_wifi_ssid_write_validation.md` (`Roadmap: Parked`): Guest WiFi SSID write operations, parked for dedicated multi-SSID test hardware.
  - `tasks/variant_api_paths_for_other_models.md` (`Roadmap: Parked`): Variant API resource path fallbacks, parked for multi-model diagnostic sweeps.
- **Declined Task Archive**:
  - `tasks/declined/renaming_entities_that_repeat_their_sub_device_word.md` (`Roadmap: Declined`): Preserves the deliberate decision not to rename 8 sub-device-repeating entities to protect user automations and dashboards from breaking changes.

### Changed

- **Generated Roadmap (`docs/ROADMAP.md`)**:
  - Generated via `.workbench/generate_roadmap.py --project huawei`.
  - Holds 1 To Be Done, 6 Maybe, 1 Blocked, 2 Parked, and 1 Declined entries with clean user summaries and dates/reasons.
- **Reference Repointing**:
  - `info/other_huawei_projects/findings_register.md`: Repointed finding `FIND-HRM-012` from `ROADMAP.md#router-ethernet-mode-support` to `tasks/router_ethernet_mode_support.md`.
  - `shared/SharedNotes/issues/x_project/closed/zte_techniques_review.md`: Repointed rows 1, 21, 24, and 29 from roadmap headings to tasks `variant_api_paths_for_other_models.md` and `router_ethernet_mode_support.md`.
- **Tasks Queue Index (`tasks/README.md`)**:
  - Added all 10 migrated open/parked/blocked tasks to the active index table with 1.42.0 version entry.

### Verified

- **Roadmap Parity**: `generate_roadmap.py --project huawei --check` exits 0 with zero drift.
- **Queue Format Check**: `check_queue_format.py --project huawei` passes with zero errors.
- **Anchor Audit**: `git grep "ROADMAP.md#"` returns 0 broken links repo-wide.

## [1.2.4-dev4] - 2026-10-16 - Login, Diagnostics, History and Library: Lockout Read Before Login; Unread Keys and Unwrapped Paths in the Download; Text History and Entity Reset; No Restart Repair

### Summary

Fourth build of 1.2.4. The lockout state is read before each login, the diagnostics download lists the payload keys no entity reads and probes 18 unwrapped paths, eight text sensors keep a transition history with change counters, and a `reset_entities` action manages which entities are enabled, the last two ported from `zte_router_5g`. The library guard installs `huawei-lte-api` 2.0.1 without the restart repair that every Home Assistant update raised. Validated on the H165-383.

### Added

- **Lockout read before login**: `_create_connection_sync`, used by `login` and `_login_internal`, reads `user/state-login` without a session first; with `lockstatus` 1 no login is sent and `HuaweiLockoutError` carries `remainwaittime`, and Integration Health reports the lockout at once, as `zte_router_5g` does. A missing field or a failed read lets the login proceed.
- **Unread payload keys in the download**: `unread_keys` lists, per polled block, the key names no description reads, found by running each `value_fn` against blocks wrapped in `_KeyRecorder`; keys read outside descriptions are declared in `KEYS_READ_OUTSIDE_DESCRIPTIONS`. Names only. On the H165-383 it lists `nei_cellid`.
- **18 unwrapped paths probed**: the paths the 2026-10-10 sweep found answering and not wrapped by the library are read by path through `_read_path`, after the existing probes, and recorded by key name; 65 probes in all.
- **Text history and change counters**: `observations.py`, ported from `zte_router_5g`, keeps the last 20 transitions of Software Version, WAN IP Address, APN, LTE Cell ID, Operator, Carrier Build, WAN IPv6 Address and Primary DNS Server in `huawei_router_5g_<entry_id>_history`, published as unrecorded `history`, `previous_version` and `last_changed` attributes, and the populated set in `huawei_router_5g_<entry_id>_observed`. Eight `TOTAL_INCREASING` counters, only Software Version Changes enabled by default. `async_remove_entry` deletes both stores.
- **`reset_entities` action**: ported from `zte_router_5g` with its eleven parameters, preview by default, refusals and response shape; device trackers are left out and `cleanup_unused_entities` is unchanged.
- **Library state on Integration Health**: `library_loaded`, `library_installed`, `library_restart_pending` and `core_huawei_lte_configured`, all unrecorded.

### Changed

- **Library guard installs without a repair**: Home Assistant's container image ships 1.11.0, core's pin, and replaces packages an integration installed, so the guard raised `library_restart_required` after every update. It now installs 2.0.1 silently, logs one INFO line, and deletes a repair left by an earlier version at every start.
- **2.0.1 endpoints read on any library**: below 2.0.1, `_call_added_endpoint` reads `voice/volte` and `monitoring/onekey_diag` through the library session, which is what the 2.0.1 methods do; `LIBRARY_ADDED_ENDPOINTS` gains the path as a fourth value. VoLTE and Router Diagnostics read a value on 1.11.0.
- **`scripts/diag_check.py`**: `unsupported` is no longer a known verdict, and both added endpoints must answer on any library.

### Removed

- **Restart repair flow**: `LibraryRestartRepairFlow`, its strings, the `unsupported` endpoint outcome, `_log_unsupported_once` and the health sensor's `unsupported` handling.

### Fixed

- **Library version read on the event loop**: found during the build's live check, `library_installed` read package metadata inside the attribute, which Home Assistant logged as blocking I/O and which went stale; it reports the version the guard reads in an executor job.
- **Tests reaching the network**: tests that patch `Connection` sent the new lockout read to the router address; an autouse fixture in `tests/conftest.py` answers it except for tests marked `login_guard_read`.

### Tests

- **`tests/test_login_errors.py`**: a reported lockout withholds the login on both paths; no lockout, a failed read and a missing field let it proceed; health reports the lockout at once.
- **`tests/test_diagnostics.py`, `tests/test_diagnostic_capture.py`**: unread keys, declared readers and names only; the 18 paths probed last and recorded by name.
- **`tests/test_text_history.py`**: transitions, the cap of 20, reload, removal, the monotonic populated set, an install with no store, and the counters.
- **`tests/test_reset_entities.py`**: ZTE's tests against Huawei descriptions, and a device tracker untouched under four option sets.
- **`tests/test_unsupported_endpoints.py`, `tests/test_library_guard.py`, `tests/test_library_contract.py`**: both endpoints on 1.11.0 and 2.0.1, the silent install, the four attributes and their recording, and each table path against its 2.0.1 method.

### Documentation

- **`README.md`**: Change History, the Reset Entities Action, the four library attributes, the lockout row, and the repairs and coexistence text without the library card.
- **`docs/library_versions.md`, `docs/DEVELOPMENT.md`, `docs/huawei_how_to_access.md`, `docs/CAPABILITIES.md`, `docs/value_min_max.md`**: the guard and its Docker cause, the path reads, the lockout read, the unread keys, the probes, the history and the reset action, with the divergences from ZTE.

### Corrected

- **1.2.0 library line no longer claims SCRAM support**: `CHANGELOG.md` 1.2.0 said the `huawei-lte-api` 2.0.1 update ensured "compatibility with modern SCRAM authentication and future firmware releases". The library implements no SCRAM: 1.11.0 and 2.0.1 define password types 0, 3 and 4 (SHA256) only, and the H165-383 logs in with SHA256. The public line now reads only that the library was updated to 2.0.1, so users are not told of a capability that does not exist. The 1.2.0 entry in this file is left as written, per `changelog_format.md`; this entry records the correction. Found by the external findings triage of 2026-10-16, finding `FIND-HRM-001`.

### Verified

- **Validation Suite**: `Fix and Validate All` of 2026-10-16 passed 35 of 35 steps: 1509 tests, coverage 100.00%, Mypy strict, Ruff, McCabe maximum 16, Sensor Manifest, Hardware Check 8 of 8 and Diag Check 39 of 39.
- **Live checks on the H165-383 and the development instance**: listed per item in the plan's Done evidence.

## [1.2.4-dev3] - 2026-10-11 - Controls and README: Refusal Messages Translated; Troubleshooting Entries Aligned with ZTE

### Summary

Third build of 1.2.4, from the owner's review of dev2 against `zte_router_5g`. The refusal messages of the expected-outage window and of the network mode select are translation keys, as in ZTE, and the README carries their troubleshooting entries, with the body text for Reboot, Reconnect, the network mode select and the SMS event cut to ZTE's form. Validated on the H165-383.

### Fixed

- **Outage refusals shown through translation keys**: the buttons, switches and select raised `HomeAssistantError(str(err))` with the English text of `HuaweiExpectedUnavailableError`, bypassing the `exceptions` section of `strings.json` that `sms_too_long` and `write_not_confirmed` already use. `helpers.expected_outage_error` raises `router_restarting` for a Reboot window and `router_reconnecting` for a Reconnect window, each with the seconds left as `{seconds}`, as `zte_router_5g` does. The API exception keeps its English text for the log.
- **Network mode refusal shown through a translation key**: the refusal of a mode outside the router's list was an English f-string; it raises `network_mode_not_listed` with `{mode}` and `{modes}`.

### Changed

- **Reboot and Reconnect `about` texts in ZTE's form**: they state the effect on the user, other controls refused until the router answers or for up to twenty seconds, and no longer describe the window mechanism; `docs/about_attribute_list.md` regenerated by `Sensor: Sync Docs`.
- **Refusal tests assert translation keys**: the eight window-refusal tests in `tests/test_button.py`, `tests/test_select.py` and `tests/test_switch.py` matched the English text; they assert the key and the placeholders.

### Tests

- **`tests/test_button.py`**: each window reason maps to its own key with `{seconds}`, and both keys exist in `strings.json` and `translations/en.json`; 2 tests.
- **`tests/test_select.py`**: the network mode refusal asserts `network_mode_not_listed` and its placeholders.

### Documentation

- **`README.md`**: two troubleshooting entries under Connection and Authentication, "The router is restarting" or "The router is reconnecting its data connection", and "Not in the router's list of network modes", in the form of the ZTE entry; the Reboot, Reconnect and Preferred Network Mode lines cut to ZTE's form with links to them; the SMS event's detection cut to one sentence.

### Verified

- **Validation Suite**: `Fix and Validate All` of 2026-10-11 passed 35 of 35 steps: 1441 tests, coverage 100.00%, Mypy strict, Ruff, McCabe maximum 15, Sensor Manifest, Hardware Check and Diag Check.
- **Live check on the H165-383**: Refresh Now pressed inside a Reconnect window was refused with "The router is reconnecting its data connection. Try again in about 60 seconds".

## [1.2.4-dev2] - 2026-10-10 - Sessions, Retries and Outage Window: No Login on a Confirmed Refusal; Reboot and Reconnect Windows; Access Reference by Topic

### Summary

Second build of 1.2.4, from plan `v124_dev2_plan.md`. A read refused on a live session no longer costs a login, a dropped request is sent once more, and a live session is logged out before it is discarded. Reboot and Reconnect open an expected-outage window on the `zte_router_5g` mechanism. The answered-endpoint history survives a restart, a new SMS is found by index and content rather than by its date string, and a network mode missing from the router's list is shown. The access reference is reorganized by topic with a behavior table per model. Validated on the H165-383; the B315s-22 was unavailable.

### Fixed

- **Read refused on a live session raises with no login**: `_execute_with_retry` logged in again on every 100003, 125002 or 125003, and the H165-383 refuses 38 reads on a live session whatever the login. A read outside a poll is now adjudicated as the fetch loop does it, by the premise and a re-read of `device_information`, each bounded by `PREMISE_TIMEOUT` (`_read_refused_on_live_session`); a live session raises the refusal with no login and no repeat, and anything else logs in once and repeats.
- **Dropped request sent once more**: a dropped request lost its endpoint for the whole poll; about one refusal in ten on the H165-383 is followed by a TCP close without a response. A non-critical endpoint that fails with `requests.ConnectionError` or `requests.Timeout` is sent once more within `ADJUDICATION_BUDGET` (`_call_once_more_if_dropped`), and the re-read of `device_information` after a refusal is retried the same way, so a drop after a refusal no longer fails the poll. A refusal is never retried. A recovered endpoint carries `retried: true` in the download's endpoint outcomes.
- **Live session logged out before a reset**: the idle reset in `_ensure_client`, the reset after Reconnect and a login over an existing client dropped a session the H165-383 keeps for about 180 s, of 10 at most. They now go through `_release_session`, which logs out in a worker thread bounded by `_RELEASE_TIMEOUT` (3 s) and then resets; a failed or slow logout never stops the reset. The resets after an expiry, an unreachable router or a Reboot make no logout.
- **New SMS detected by index and content, independent of the date**: `_check_new_sms` found new messages by comparing `Date` strings, which the H165-383 gives as local time with no offset, so a message received in the hour repeated at a clock change read as older than the last one seen. A message's identity is now its index and a hash of its sender and content (`_sms_identity`); the first poll's baseline stays, an inbox that starts empty takes the baseline, and seen identities are kept, so a message that returns to the 20 read after a delete does not fire again. The event payload is unchanged.
- **Network mode outside the router's list shown in the select**: a current mode outside the list read unknown, because Home Assistant reports a select whose current option is not among its options as `unknown`. The current mode is added to the options, with the router's list or the full fallback set, and a write of that added mode is refused with an error naming the router's list, with no request sent.

### Added

- **Expected-outage window after Reboot and Reconnect**: `HuaweiExpectedUnavailableError` (a `HuaweiConnectionError`), `ExpectedOutage`, `open_expected_outage`, `close_expected_outage`, `outage_bypass` (a context variable), `refuse_during_outage` and `outage_probe` in `api.py`, and `async_start_outage_checks`, `_async_outage_check`, `_async_closing_poll`, `async_cancel_outage_check` and `outage_active` in `coordinator.py`. `_locked` refuses every request inside a window, on entry and once the lock is held, so a poll queued behind the command is refused rather than sent; the coordinator skips a poll inside a window, or one the gate refused, with no warning, strike or health change. The check reads `user/state-login` without a session every `OUTAGE_CHECK_INTERVAL` (5 s) and closes the window on the first answer through a closing poll, which passes the gate, runs while polling is paused, and counts no strike when it fails. `reboot()` opens its window only after `user/state-login` draws no answer within `REBOOT_VERIFY_SECONDS` (20 s) and raises when the router is still answering. A Reconnect window opens at once, probes every `OUTAGE_PROBE_FAST` (1 s) for a drop and closes at `OUTAGE_HOLD` (20 s) when none comes. The caps are `OUTAGE_CAP_REBOOT` (240 s) and `OUTAGE_CAP_RECONNECT` (60 s); a window past its cap counts as closed, a router silent at the cap is logged as a warning, and unload cancels the check timer. Refresh Now, Clear Traffic, the switches and the select refuse inside a window with the seconds left, the switches and select logging a warning without a traceback.
- **One rebuilt retry of a refused write**: `HuaweiWriteRefusedError` (a `HuaweiConnectionError`) marks a write refused with a session code, and `_retry_once_on_refusal` sends the write once more after a fresh login, as `zte_router_5g` does. `RETRIED_ON_REFUSAL` names the wrapped writes: `clear_traffic_statistics`, `set_mobile_data`, `set_net_mode`, `set_wifi` and `set_guest_wifi`. SMS send, SMS delete, Reboot and Reconnect are not wrapped and raise. Every write path passes `write=True` to `_execute_with_retry`.
- **Answered-endpoint history persisted**: the coordinator saves the set of endpoints that have answered under `answered_endpoints` in the entry's uptime store whenever the set changes (`_persist_answered`). The restored set is held apart from `api.answered_endpoints`: the health sensor reads the union, and the refusal judgement reads only the current run's set. A store written before this build loads and starts empty.

### Changed

- **McCabe complexity below 16**: `get_data` (18) is split into `_fetch_tasks`, `_fetch_one` and `_fetch_all`, and `_async_update_data` (19) into `_fetch_with_session_retry`, `_handle_auth_or_timeout`, `_handle_lockout` and `_handle_fetch_failure`, with no change of behavior. The maximum is 15.
- **Reboot and Reconnect `about` texts describe the window**: the button texts and their rows in `docs/about_attribute_list.md` replace the follow-up refresh with the outage window.
- **SMS delete check constants in ZTE's form**: `SMS_DELETE_CHECK_ATTEMPTS` and `SMS_DELETE_CHECK_INTERVAL` become `SMS_DELETE_VERIFY_SECONDS` (4) and `SMS_DELETE_VERIFY_INTERVAL` (2), a total wait and an interval, which keep three reads 2 s apart. The comment and `docs/DEVELOPMENT.md` cite the H165-383 measurement of 2026-10-09 in place of "provisional".
- **Tests that encoded the old behavior**: the nine follow-up-refresh tests in `tests/test_coordinator.py` are replaced by outage-window tests; the SMS tracking tests seed identities, not dates; `test_reboot_success` and the reboot logout test stub the silence check; `test_the_store_record_carries_every_latch` allows the `answered_endpoints` key; `tests/test_coordinator_construction.py` checks `_outage_unsub`; the two expiry-capture tests in `tests/test_diagnostic_capture.py` set a served premise so no premise request leaves the test; the `mock_coordinator` fixture sets `supported_net_modes` to `None`, as on a coordinator before login.

### Removed

- **Follow-up refresh after Reboot and Reconnect**: `async_schedule_refresh` and `async_cancel_scheduled_refresh` removed from `coordinator.py`; the window's closing poll replaces them, and unload cancels the outage check instead.
- **Refresh delay constants**: `REBOOT_REFRESH_DELAY` and `RECONNECT_REFRESH_DELAY` removed from `const.py`.

### Tests

- **`tests/test_api.py`**: a refused read on a live session makes no login; an expired session logs in once and repeats; a dropped request is retried and recorded; a refusal is not retried; a drop of the re-read after a refusal is not a lost session; the idle reset and the reset after Reconnect log out; an expired session and a Reboot make no logout; a hanging logout does not delay the reset; no Reboot window before the router is silent; the window opens once it is; Reconnect opens its window at once; every request inside a window is refused before it is sent; the bypass lets the closing poll through; logout is never refused.
- **`tests/test_write_refusal.py`**: a refused wrapped write is sent once more after a fresh login; an unwrapped write refused with a session code is not resent; the registry holds only the complete-state writes.
- **`tests/test_coordinator.py`**: nine outage-window tests (poll skipped, queued poll skipped, closing on the first answer through the bypass, silent router, Reconnect hold, cap reported, cap treated as closed, failed closing poll, timer cancelled on unload); four answered-history tests (degraded after a restart, restored name kept from the judgement, save on a change to the set alone, upgrade sequence over an old store); three SMS tests (repeated hour, reused index, empty inbox baseline).
- **`tests/test_select.py`**, **`tests/test_button.py`**, **`tests/test_init.py`**: the added current mode and its refused write; the buttons start the outage checks and Refresh Now is refused inside a window; the delete check's sleeps follow from the total and the interval with three reads.
- **Mutation verification**: each new behavior's test failed with the change removed: the read adjudication, the write retry, the dropped-request retry, the session release, the poll skip, the request gate, the health union with the restored set, the identity-based SMS detection (the old function restored from the last commit), the added select option and a fourth delete read. Each file was restored by copy and its bytecode deleted.

### Documentation

- **`docs/huawei_how_to_access.md`**: rewritten by topic (how the API is reached; connection and sessions; error codes; reads; writes and commands; SMS; field formats; library versions; not measured), each topic with a behavior table carrying a column per model and a source column. Every fact of the previous version is mapped to a section or recorded as dropped in an inventory kept with the project notes. Removed as accounts of how facts were found, with the facts kept: that an earlier revision of the document claimed the integration ran anonymously; that `Connection.logout()` hid a session leak behind a `type: ignore` for a release line; that the Clear Traffic button could not have worked before `set_clear_traffic`; that an earlier proposal would have exposed `insertstatus` in place of `type`; and that a review listed `ImeiSvn` for redaction before it was withdrawn. A country code and an operator name were removed. Section links from `docs/DEVELOPMENT.md`, a task file and the `extra_fields` notes were updated for the renamed sections "Error codes", "Connection and sessions" and "The voice group is readable".
- **`docs/DEVELOPMENT.md`**, **`AGENTS.md`**: the wrapper's adjudication and write retry, the session release, the outage window, the persisted history, the delete-check values and the added select option.
- **`README.md`**, **`docs/CAPABILITIES.md`**: the Reboot and Reconnect windows, the SMS event's detection and date, the `not_served` attribute across restarts, and the network mode select.

### Verified

- **Validation Suite**: `Fix and Validate All` of 2026-10-10 passed 35 of 35 steps: 1439 tests, coverage 100.00%, Mypy strict (17 source files), Ruff, McCabe complexity (maximum 15, `_compute_health`), Assertion Audit, Test Depth, IQS Static, Hassfest, Repo Links, Markdown Links, Sensor Manifest, Hardware Check 8/8 and Diag Check 39/39. The first run that day failed on coverage (99.17%, the new error paths) and on one test with no assertion; tests were added for each uncovered line.
- **Live checks on the H165-383**: polling and health unchanged after the refactor (health `ok`); a refused read through the wrapper made 0 logins with the premise `refused`; after a burst of 10 logins 8 sessions opened before `108003`, so 2 were held; Reconnect refused Refresh Now with about 60 s left and closed its window through its closing poll at about 24 s; two Reboots returned once the router was silent (10.5 and 11.3 s), refused Refresh Now with about 240 s left and closed at 77.5 and 72.2 s, health `ok` throughout; a message sent from the MC7010 arrived in 2.4 s and fired one event, and two forced refreshes fired none; its delete through the service returned in 1.24 s with no wait; the select read `Auto` with the router's three options.

### Notes

- **Reboot window opened under the lock**: `reboot()` and `reconnect()` open their window before releasing the API lock, so a poll queued behind the command meets the gate. A window opened by the button after the call returned, as in `zte_router_5g`, would have let that poll reach a router going away.
- **No reset follows a network-mode change**: the plan named it among the resets that discard a live session; `set_net_mode` makes none, so it has no logout.
- **Uptime latch warning after a Reboot run 50 s after a Reconnect**: the stored connection counter was 21 s and the live counter after the reboot 25 s, so the latch logged its "moved without a counter drop" diagnostic and re-anchored correctly. A second Reboot with the counter at about 17 minutes logged no warning.
- **Fake transport**: `dialup/dial` and `device/control` answer `100002` unless a test serves `OK`, which the new Reconnect and Reboot tests do.

### Known

- **No live check on the B315s-22**: the unit was offline; `Sensor: Verify HA` reports 116 issues, all on the B315 entry, and none on the H165-383 entry.
- **The dropped-request retry is not exercised live**: a drop cannot be provoked on demand; it is covered by the fake transport.
- **A write refused with a session code has not been seen on any model**: the wrapped retry is covered by the fake transport.

## [1.2.4-dev1] - 2026-10-09 - Login, SMS and Diagnostics: Lockout Outcome Separated; SMS Delete Checked; Phone Tokenization and Capability Values Added

### Summary

First build of 1.2.4, from plan `v124_dev1_plan.md` and the assessment of the Huawei issue queue against the 31 ZTE techniques. A rejected login and a router lockout now have their own outcomes, and only an expired session is retried. SMS deletes are checked against the inbox, and the diagnostics download tokenizes phone numbers by shape and records capability flag values. Validated on the H165-383; the B315s-22 was unavailable.

### Fixed

- **Credential failures classified as authentication errors; lockout given its own outcome**: `api.py` `login` and `_login_internal` caught only the wrong-username (108001) and wrong-password (108002) exceptions, so a wrong pair (108006) and a lockout (108007) fell into the generic handler as `HuaweiConnectionError`. Both now catch the parent `LoginErrorInvalidCredentialsException`, raising `HuaweiAuthError` for all three credential codes, and catch `LoginErrorUsernamePasswordOverrunException` to raise the new `HuaweiLockoutError`. The setup, reauth, reconfigure and options steps show `login_attempts_exceeded`, the download's login record reads `lockout`, and the coordinator holds the last values for 3 failed polls and then raises `UpdateFailed` naming the lockout, with no repair and no reauth.
- **Rejected login attempted once per poll, not twice**: the coordinator retried `get_data` on any `HuaweiAuthError`, so a rejected login made a second attempt in the same poll toward a lockout whose threshold is unmeasured. The fetch path raises `HuaweiSessionExpiredError`, a `HuaweiAuthError` subclass, for an expired session, and the coordinator retries only that.
- **Operator sensors read unknown on a router with no SIM**: `net.current_plmn` answers the string `FAILED` on a B315s-22 with no SIM, and the `operator`, `plmn` and `operator_search_mode` value functions called `.get` on it. `sensor.py` `_current_plmn` returns `{}` for any answer that is not a mapping, and the download lists the three sensors under `no_value`, not `raised`.
- **Phone numbers tokenized by shape under any key**: `diagnostics.py` tokenized phone numbers only under five key names. `_sweep` now tokenizes a value that is wholly an international number (`+` and 8 to 15 digits) or a national one (10 or 11 digits starting with `0`), matched by `_PHONE_RE` with `fullmatch`.
- **SMS delete checked; delete all pages through the inbox**: `async_delete_sms` reported success without checking, and `async_delete_all_sms` read one page of 50. A delete is checked by re-reading the first local inbox page, up to `SMS_DELETE_CHECK_ATTEMPTS` (3) reads `SMS_DELETE_CHECK_INTERVAL` (2 s) apart, and fails naming the index while the message is listed. Delete all reads the local inbox in pages of `SMS_LIST_PAGE_SIZE` (50), deletes beyond `keep_last`, reads again, and fails when a pass leaves no fewer messages than it started with.

### Added

- **Capability flag values in the diagnostics download**: the ten `CAPABILITY_PROBES` endpoints, the new `dial_up_feature_switch` probe (`dial_up.dialup_feature_switch`), and `classify` and `multimode` of `device_basic_information` keep their values in the probe record. `_publish_probes` publishes a number as it is, text only under `CAPABILITY_TEXT_KEYS`, and any other value as a marker naming its type. Every other probe stays key names only. The probe set is 47.
- **`additional_state` attribute on the Mobile Connection sensor**: `HuaweiMobileConnectionSensor` names the `ConnectionStatusEnum` state for 900 and 902 to 906 through `CONNECTION_STATE_TEXT` and `_with_about`, and none for 901. The attribute is in `_unrecorded_attributes`; the on and off state is unchanged.

### Changed

- **Session-expiry tests raise `HuaweiSessionExpiredError`**: `test_a_session_expiry_is_retried_once_before_counting` (`tests/test_coordinator_poll_path.py`) and `test_coordinator_seamless_retry` (`tests/test_reliability_ext.py`) raised `HuaweiAuthError`, which the coordinator no longer retries.
- **SMS delete tests run over a stateful inbox**: the two `tests/test_init.py` delete tests drove a mocked coordinator whose list never changed, which a checked delete reads as a delete that did not take; six tests over the fake transport's inbox replace them.
- **Session statements point to one rule**: the `probe_liveness` docstring and a `coordinator.py` comment no longer state that the router permits one login; they point to "A login is required" in `docs/huawei_how_to_access.md`.

### Tests

- **`tests/test_login_errors.py`**: drives 108001, 108002, 108006 and 108007 through the fake transport into the API, config flow and coordinator; 26 tests.
- **`tests/test_current_plmn_guard.py`**: feeds `FAILED` and four other non-mappings to each operator value function and checks `entity_resolution`; 17 tests.
- **`tests/test_api_lock_concurrency.py`**: a poll with a write, two writes and two logins, each asserting at most one library call at a time, plus a positive control showing two unlocked calls as 2; 4 tests.
- **`tests/test_capability_values.py`**: value records for the capability probes, names only for other probes, type markers, and tokenization of a MAC and a phone number under `classify`; 7 tests.
- **Phone-shape, attribute and SMS cases**: `tests/test_diagnostics.py` seeds a phone number under a made-up key and checks the edges; `tests/test_binary_sensor.py` covers 900 to 906; `tests/test_init.py` covers the checked delete and paged delete all over the `inbox`, `kept_on_delete` and `fill_inbox` additions to `tests/transport.py`.
- **Mutation verification**: each new test failed with its fix removed, including the two-leaf catch restored, the lockout branches removed in `api.py` and `coordinator.py`, the retry on a rejected login restored, `_locked` removed from `login`, `get_data` and `delete_sms`, and the delete check removed. Each file was restored by copy with a matching checksum.

### Documentation

- **`docs/huawei_how_to_access.md`**: login error table of six codes (108001, 108002, 108003, 108006, 108007, 115002), each with the library's meaning and exception; the session rule stated once under "A login is required"; "Busy" kept separate; probe count 47.
- **`docs/DEVELOPMENT.md`**: four success patterns with their known limits, including that the lockout path is untested on a router and that a lockout at startup is logged as a generic initialization failure.
- **`README.md`**: the lockout error and its troubleshooting entry, the SMS delete check, and the `additional_state` attribute.
- **`docs/CAPABILITIES.md`**: probe count 47 and the phone-shape rule.

### Verified

- **Validation Suite**: `Fix and Validate All` of 2026-10-09 07:37 passed 33 of 35 steps: 1390 tests, coverage 100.00%, Mypy strict (17 source files), Ruff, McCabe complexity (maximum 19, `_async_update_data`), Assertion Audit, Test Depth, IQS Static, Hassfest, Repo Links and Sensor Manifest. `Manifest Version` failed on manifest 1.2.3 against the 1.2.4 changelog headers, and `Markdown Links` failed on HTTP 504 answers from GitHub. After `manifest.json` moved to 1.2.4, the owner's full `Fix and Validate All` and the shared `Format All` and `Validate Fast` passed clean on 2026-10-09.
- **Hardware Verification**: H165-383: Hardware Check 8/8 and Diag Check 39/39. The download of 2026-10-09 06:38 records 47 probes and `coulometer_enabled` 0, `nrProductEnable` 1, `volte_enabled` 0, `daily_statistic_limit_enable` 0, `classify` `cpe` and `multimode` 0. Compared with the previous download, 49 values changed, all volatile, and no phone token was added.

### Notes

- **API lock overlap counted at the worker-thread boundary**: `requests_mock` sends every request under one process-wide lock (`requests_mock/mocker.py`, `_send_lock`), so a counter inside the fake transport read 1 with or without the API lock, and all three lock-removal mutants survived. `api.py` makes every library call through `asyncio.to_thread`, so the count wraps that call.
- **Ruff `TRY301` resolved by helpers**: two `raise` statements inside `try` blocks in the SMS delete services moved into `_confirm_deleted` and `_delete_beyond`.
- **McCabe maximum raised from 18 to 19**: the `HuaweiLockoutError` branch added to `_async_update_data` adds one path. Reduction is owned by the task `reduce_mccabe_complexity_below_16.md`.

### Known

- **Lockout path untested on a router**: each failed attempt counts toward a lockout whose threshold is unmeasured; reading the lock counters is owned by `read_the_lockout_counters_by_creating_a_lockout.md`.
- **No live check on the B315s-22**: the operator sensors with no SIM and that unit's capability values wait for its availability.
- **SMS delete timing provisional**: the 3 reads 2 s apart are unmeasured until an attended delete times the router.

## [1.2.4-dev0] - 2026-10-09 - Documentation: Capabilities Dossier Creation and Comprehensive Changelog Remediation

### Summary

- **Capabilities Dossier**: Created the comprehensive architectural and feature inventory dossier (`docs/CAPABILITIES.md`) covering all verified capabilities, interfaces, technical guarantees, and version lineage from `v1.0.1` through `v1.2.3`.
- **Changelog Local Remediation**: Remediated all 186 entries in `docs/changelog_local.md` to achieve full compliance with `changelog_format.md`, standardizing header titles (`CF-101`) and bold topic lead-ins on all bullets (`CF-102`/`CF-202`).
- **User-Facing Changelog Standardization**: Standardized release summaries and headers in `docs/CHANGELOG.md` to align with canonical format standards.

### Added

- **Capabilities Reference Dossier**: Added `docs/CAPABILITIES.md` documenting verified architectural subsystems, including session management and refusal adjudication, single-flight mutex locks, multi-platform entity architectures, and automated self-healing repair flows.

### Changed

- **Internal Changelog Standardization**: Remediated all 186 historical version entries across `docs/changelog_local.md` to strictly enforce `Subsystem: Action and Outcome` headers (`CF-101`) and lead-in bold bullet formatting (`CF-202`).
- **TOC Synchronization**: Updated internal changelog Table of Contents to maintain 1:1 parity with all version headers (`CF-103`).
- **Audit Status Verification**: Appended document audit metadata certifying complete header and bullet verification per `changelog_format.md`.

## [1.2.3] - 2026-10-06 - Release: Refused Endpoint Setup Resilience, Uptime Reconciliation, and Core Coexistence

### Summary

- **Refused Endpoint Setup Resilience**: Router models that decline optional diagnostic endpoints no longer cause integration setup or polling to fail with authentication or connection errors.
- **Uptime and Reboot Tracking**: Router uptime and connection duration timestamps persist across Home Assistant restarts and automatically detect reboots that occurred while Home Assistant was stopped.
- **Home Assistant Core Compatibility**: Prevents dependency conflicts when running alongside Home Assistant's built-in Huawei integration, adding an automated background update and restart notification when needed.
- **Minimum Home Assistant Version**: Requires Home Assistant 2025.2.0 or newer to align with Python 3.13 runtime requirements.

### Breaking

- **Minimum Home Assistant Version**: The minimum supported Home Assistant version is now 2025.2.0 (Python 3.13+). Systems running earlier versions of Home Assistant must update Home Assistant before installing this release.

### Added

- **Not-Served Endpoint Tracking**: Added the `not_served` attribute to `sensor.*_integration_health`. Unsupported endpoints that the router refuses are tracked under this attribute without taking error strikes or marking integration health as degraded.
- **Clock Drift Diagnostics**: Added clock drift attributes (`drift_rate_pct`, `drift_intervals`, and `drift_measured_seconds`) to `sensor.*_integration_health` and diagnostic downloads to monitor counter accuracy.
- **Library Restart Repair Notification**: Added a fixable Home Assistant Repair issue (`library_restart_required`) that notifies the user to restart Home Assistant after an automated library update.

### Changed

- **Coexistence with Built-In Huawei Integration**: Widened the `huawei-lte-api` requirement range to `>=1.11.0,<2.0.2` in `manifest.json`. This avoids package conflicts on installations running Home Assistant Core's built-in Huawei integration while installing 2.0.1 when safe.
- **Diagnostic Download Reporting**: Diagnostic downloads now include endpoint response classifications, router error codes, entity evaluation statuses, and capability probe results for unpolled endpoints.

### Fixed

- **Refused Endpoint Polling and Setup Resilience**: Non-critical endpoints that return router error codes (such as `100003`, `125002`, or `125003`) no longer fail integration setup or regular polling cycles. The integration checks session validity to distinguish an endpoint refusal from an expired session.
- **Uptime Timestamp Persistence Across Restarts**: Router uptime and connection timestamps are now stored persistently across Home Assistant restarts. Reboots occurring during Home Assistant downtime are detected on startup, preventing `sensor.*_uptime` and `sensor.*_connection_uptime` from showing frozen or stale timestamps.

## [1.2.3-dev16] - 2026-10-05 - Polling Engine: Distinguish Endpoint Refusals from Session Expiry

Plan `v123_dev16_plan.md`. A B529s-23a (Magenta Austria, firmware 11.182...) failed setup with `invalid_auth` although the login worked. `api.py` read a `100003`, `125002` or `125003` from any endpoint as an expired session, so one refused optional endpoint failed the poll. The fetch loop now tells a refusal from an expiry, the diagnostics download records how it was judged, and Integration Health no longer reports a standing refusal as a lost capability.

### Fixed

- **Refused endpoint poll and setup isolation**: A non-critical endpoint returning error codes `100003`, `125002`, or `125003` no longer causes poll or setup failure. A one-time anonymous read of `device.information` confirms that the router refuses it without a login. `device_information` is then read again on the session, and an answer means the session is live, so the endpoint is recorded `refused` with `judged: live_session` and the poll continues. Where the premise is not confirmed, or more than 10 s of the 30 s are used, the history of the run decides: an endpoint that has never answered is a refusal and one that answered earlier is an expiry. `device_information` is never adjudicated.
- **The premise and the history are guarded against a reset.** A client generation counter, incremented by every reset, discards a write made by a worker thread that the coordinator's timeout orphaned. The premise is cleared by a reset and the history is not.

### Added

- **Integration Health attribute `not_served`.** An endpoint the router refuses with its own code on a poll, and that has never answered in the run, is listed under `not_served` and takes no strike, so severity stays `ok`. An endpoint that answered earlier and now refuses still reads `degraded`, and a timeout is not a router code. The attribute joins the unrecorded set and both snapshot defaults, and the README attribute table and the template note now name only attributes the sensor publishes.
- **Download evidence.** `premise` (the outcome and code of the anonymous read, or `not_made`), `probe_sessions_lost`, the `judged` value on a refused endpoint, and the probe outcomes `not_run` and `session_lost`.
- **Probe sweep session check.** The sweep holds the API lock, reads `device_information` after any probe that does not answer, logs in again through `_login_internal` after a `100003` from that read and repeats the probe, at most twice per sweep, and stops at a deadline of 20 s, after a failed login, after a third loss or if the client was reset under it. A connection error from the read is unknown and causes no login.
- **`scripts/diag_check.py` modes.** `--mid-poll`, `--refusal`, `--refusal-expired`, `--polls N` with `--expect-not-served`, `--entry` to name the entry (the redaction secrets come from the same entry), a login counter with a bound of 12 that also stops at the first `LoginErrorAlreadyLoginException`, and `check_probes` accepting `not_run` and `session_lost`. The existing `--sabotage` mode is unchanged.
- **Tests.** `tests/test_refused_endpoint.py`, with the transport extended to model a login-only `device/information`, an ended session, a refusal per endpoint, an anonymous connection error and a mid-poll hook; new cases in `tests/test_config_flow.py` (the real validation with a refused endpoint), `tests/test_integration_health.py`, `tests/test_diagnostic_capture.py`, `tests/test_diagnostics.py`, `tests/test_diag_check_stability.py`, `tests/test_entity_hygiene.py` and `tests/test_coordinator_construction.py`.
- **Documentation.** The rule, its bounds, the known limits and the per-model measurements of the H165-383 and the B315s-22 in `docs/huawei_how_to_access.md`, a success pattern in `docs/DEVELOPMENT.md`, a README Compatibility line, an `AGENTS.md` pointer, and a correction of recommendation 3 of the ecosystem review.

### Changed

- **`test_get_data_mid_fetch_auth_error`** now takes the premise as confirmed and has the re-read refused, which is the case in which a signal from a non-critical endpoint is still an expiry.
- **The two exact-attribute tests** include `not_served`, and `NOT_SERVED_ATTRIBUTE` is held to the same unrecorded rule as the others.
- **The docstring of `probe_diagnostic_endpoints`** states the lock and the single login after a lost session. Its dated measurements of 2026-09-07, including the 42 calls, are unchanged.

### Defects found during the build

- **The fake transport did not carry the session.** `requests_mock` does not carry the library's cookie jar and the library sends its token header only when it holds one token, so a session marker based on either failed after the library's own reload on `125002`. The premise check's connection is now the one built with `PREMISE_TIMEOUT`, which marks an anonymous client.
- **The fake transport never served `user/state-login`**, so the library never logged in and every request ran without a session. `user/state-login` is now in the default payloads.
- **Complexity reached 20 in `get_data`** and the session-signal handling was moved into its own method, which brings the maximum to 18.
- **Coverage fell to 99.60%** on the premise connection failure, the re-read failures and three sweep login paths, and each was given a test.
- **New suppressions failed the reviewed allow-list** (`N818` and three `type: ignore` in tests) and were removed by renaming the stop exception and by writing the instance attributes through `__dict__`.

### Verified

- **Validation Suite**: 1311 tests, coverage 100.00%, Mypy strict (17 source files), Ruff, McCabe complexity (maximum 18 in `get_data`), Assertion Audit, Test Depth, IQS Static, Repo Links, Sensor Manifest in sync, Prettier, Markdown lint and Codespell on the changed documents.
- **Mutation Verification**: Mutation proofs for the unconditional raise, the re-read, the premise check, the history, the clear on reset, both generation checks, the canary, the lock, the unlocked login, the sweep deadline and the reset check, each failing the matching test, and for the never-answered and router-code conditions of `not_served`.
- **Hardware Verification**: Live checks (record in `shared/ProjNotes/Notes-ha-huawei-router-5g-monitor/local_only/captures/refused_endpoint_live_check.md`). H165-383: `--sabotage` 10 of 10, `--mid-poll` 22 of 22, `--refusal` 25 of 25, `--refusal-expired` 23 of 23, and the Integration Health reading after three polls 22 of 22 with `not_served` empty, 13 logins in all. B315s-22: `--sabotage` 10 of 10, and every dev16 check passed in the other four runs, including `not_served` holding the five endpoints the router refuses and none degraded, 13 logins, with polling paused. Two clean-pass checks of `diag_check.py` that assume a router answering `voice_volte` and `onekey_diag`, and one that assumes no rejection remains, fail on the B315s-22 by design and were not changed. **The router's own refusal of a polled endpoint was not observed.** `shared/ProjNotes/Notes-ha-huawei-router-5g-monitor/local_only/captures/refused_endpoint_live_check.md`): `--sabotage` 10 of 10, `--mid-poll` 22 of 22, `--refusal` 25 of 25, `--refusal-expired` 23 of 23, with 12 logins in all. **The router's own refusal was not observed.** The B315s-22 checks and the Integration Health reading after three polls have not been run.

## [1.2.3-dev15] - 2026-10-05 - Dependencies & Repairs: Dependency Range Widening, Startup Guard, and Restart Repair

Plan `v123_dev15_plan.md`. Resolves the GitHub hassfest failure caused by `huawei-lte-api==2.0.1` against Home Assistant core's pin of 1.11.0, keeps the integration working on either version, installs 2.0.1 when it is safe to, and records the behavior of each version in `docs/library_versions.md`.

### Added

- **Requirement range `huawei-lte-api>=1.11.0,<2.0.2`** in `manifest.json` and `.validate/requirements_custom.txt`, carried into `.validate/requirements_test.txt` by the sync. Hassfest reports `Invalid integrations: 0` with the range. The negative control, run once with `huawei-lte-api==2.0.1` temporarily in the manifest, reported `Invalid integrations: 1` with the requirement conflict against core's `==1.11.0`, and the manifest was restored.
- **Version gate for two endpoints.** `voice.volte` and `monitoring.onekey_diag` exist only from library 2.0.1. `LIBRARY_ADDED_ENDPOINTS` in `const.py` lists them with their first version, and `api.py` skips them with the new outcome `unsupported` when `huawei_lte_api.__version__`, the version of the modules in memory, is older. The gate is the loaded version and not whether the method exists, so a misspelt or renamed method on a library that should have it is recorded `unavailable` and fails the contract test. A skipped endpoint writes no rejection, is excluded from the degraded-capability count in `coordinator.py`, and is logged once at INFO.
- **Startup library guard**, `library_guard.py`. A background task started last in `async_setup` installs `huawei-lte-api>=2.0.1,<2.0.2` when no core `huawei_lte` entry exists, the installed version is older, and `skip_pip` and `skip_pip_packages` allow it. The installer call is shielded with a 180 s timeout, a timeout or cancellation is an unknown outcome, and every failure is logged with its traceback.
- **Restart repair.** `library_restart_required` is a domain-level, fixable repair raised only after a verified install. Its flow in `repairs.py` restarts Home Assistant on submit and aborts with `restart_failed` if the restart service raises. It is cleared at any start where a core entry exists or the loaded library is 2.0.1 or later, and when the last entry is removed.
- **Reference document** `docs/library_versions.md`: behavior per version, how the range, guard, gate and repair interact, the measurements, accepted limits, and numbered procedures for core moving to 2.0.1, core moving to 2.0.2 or above, and the library releasing 2.0.2 or above.
- **Tests.** `tests/test_unsupported_endpoints.py`, `tests/test_library_guard.py`, new cases in `tests/test_library_contract.py`, `tests/test_diag_check_stability.py`, `tests/test_repairs.py`, `tests/test_init.py`, and an autouse fixture in `tests/conftest.py` that fails any test reaching the real installer at teardown.

### Changed

- **`scripts/diag_check.py`** accepts `unsupported` only for the two added endpoints and only when the loaded library is older than their first version, requires both to read `answered` on a library that has them, and its sabotage check no longer counts `unsupported` as a disturbed endpoint, so it cannot pass on 1.11.0 when the sabotage did not take effect. The Diag Check passes 34 of 34 on 1.11.0 and 38 of 38 on 2.0.1.
- **Existing tests updated.** Two diag-check payload-accounting tests now declare an old library, because the new check requires the two added endpoints on a new one. `test_the_fixable_repair_is_the_one_with_a_fix_flow` expects both fixable keys, `_declared_repair_keys()` reads the new constant, the removal tests in `test_init.py` gain last-entry and non-last-entry cases, and two mock-hass setup tests patch the guard.
- **Documentation.** README (a short reference under Compatibility & Tested Devices, a new "Running Alongside Home Assistant's Huawei LTE Integration" section under Under the Hood, and the Repairs section), `docs/DEVELOPMENT.md`, `docs/ha_compatibility.md`, `AGENTS.md` and `docs/test_guards.md`.

### Defects found during the build

- **Plan defects, before any code.** Five reviews of the plan found 35 findings, all applied before the build, among them a Diag Check that rejected `unsupported`, a repair-key sweep tied to `REPAIR_NAMES`, a version gate that read the disk instead of the loaded modules, and an autouse fixture that the guard's own handler would have defeated.
- **A new strings block was first written with literal newlines**, which is invalid JSON; it was caught by loading the file and rewritten.
- **The contract test's regex lost its `\b` boundary** in an escaped write, so the literal-call test could not fail; the mutation proof showed it passing with a literal call added, and it was corrected and proven.
- **The guard's exception test bypassed the real handler** by patching the outer function, and raised an unretrieved task exception; it now patches the inner function.
- **Ruff removed the guard's `noqa: BLE001` comments as unused**, because the handler logs the traceback, which left a dead allow-list entry; the entry was removed.
- **The new required checks in `diag_check.py` broke two existing payload tests**, which now declare an old library.
- **Coverage and test depth.** `installed_library_version` was never run unpatched and `library_restart_required` was never driven beside a poll; three tests and one polling test were added, and an unreachable branch in `_log_unsupported_once` was removed.
- **Repo Links.** Three links to the new, uncommitted document were replaced with plain file names.

### Verified

- **Full Validation**: Full validation on the final state, core entry absent and library 2.0.1: 1162 tests, coverage 100.00%, Test Depth, Mypy strict (17 source files), Ruff, complexity (max 17), Hassfest 0 invalid, Repo Links 130 links, Zizmor, Hardware Check 8 of 8, Diag Check 38 of 38, and the Diagnostics Recovery task 8 of 8.
- **Type & Contract Checks**: Mypy strict passes on library 1.11.0 and on 2.0.1, the contract tests pass on both, and the dev container was restored to 2.0.1.
- **Mutation Proofs**: Mutation proofs: replacing the version gate with an existence check, adding a literal call to `api.py`, disabling the core-entry check, the post-install re-read, the `skip_pip` return, the exception handling, the shield, the background task, the last-entry clearing, the factory dispatch and the restart-failure abort each fail the matching test.
- **Hardware Verification**: Live check (record in `shared/ProjNotes/Notes-ha-huawei-router-5g-monitor/local_only/captures/library_coexistence_live_check.md`): the guard installed 2.0.1 at start, raised the repair, and submitting it restarted Home Assistant onto 2.0.1 with both endpoints `answered`. With a core entry present, two restarts left the library on 1.11.0 with both endpoints `unsupported`, health `ok`, no repair and no log errors.

## [1.2.3-dev14] - 2026-10-04 - Code Quality: Suppression Allow-List and Repair Flow Return Types

### Fixed

- **`test_every_suppression_is_on_the_reviewed_allow_list` failed on `diag_check.py:75` and `hardware_check.py:79`.** C-036 added `import homeassistant  # noqa: F401` to both scripts, and neither was on `ALLOWED_SUPPRESSIONS`. Two entries added to `tests/test_entity_hygiene.py` with the reason, worded as in `zte_router_5g`. The reason was checked: `__init__.py` imports `voluptuous` before any `homeassistant` import.
- **Mypy Strict reported two `return-value` errors at `repairs.py:54` and `:56`.** `async_create_entry` and `async_show_form` on `RepairsFlow` return `RepairsFlowResult`, and the steps were annotated `data_entry_flow.FlowResult`. Both steps now return `RepairsFlowResult`, imported from `homeassistant.components.repairs`, which is what `zte_router_5g/repairs.py` uses. The `data_entry_flow` import was removed. The errors were not caused by the C-037 overrides.

### Verified

- **Hygiene & Strict Checks**: `tests/test_entity_hygiene.py` and the repairs tests: 40 passed. `Mypy: Strict Check`: no issues in 16 source files.

## [1.2.3-dev12] - 2026-10-04 - CI & Dependencies: Shared Workflow, Toolchain Updates, and Import Sorting

### Bumps

- **Shared CI**: Bump `.github` Shared CI Validation via SHA from v2.0.16 to v2.0.17

- **Validate Bump**: Update `zizmor` from 1.30.0 to 1.30.1
- **Validate Bump**: Update `mypy` from 2.3.1 to 2.4.0
- **Validate Bump**: Update `ruff` from 0.16.5 to 0.16.9
- **Validate Bump**: Update `check-jsonschema` from 0.38.0 to 0.38.2
- **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.364 to 0.13.367

### Changed

- **`pyproject_common.toml`**: added `[lint.isort]` with HA core's four settings (`force-sort-within-sections = true`, `known-first-party = ["homeassistant"]`, `combine-as-imports = true`, `split-on-trailing-comma = false`), and added `"ICN002"` to `select`. HA core pairs `ICN002` with a `probatio` → `vol` banned alias; that alias was not adopted, so the rule currently flags nothing.

- **Import order sorting**: Configured `force-sort-within-sections` to sort plain `import x` and `from x import y` statements together alphabetically within each section, so `from pathlib import Path` now precedes `import sys`. `split-on-trailing-comma = false` joins wrapped import lists that fit on one line.

## [1.2.3-dev11] - 2026-09-23 - Documentation: Guard Test Table Consolidation and Rationale Relocation

### Summary

`AGENTS.md` aligned with the updated `agents_md_index.md` specification. The "Tests that will stop you" table is trimmed to one line per row, with each row's rationale moved verbatim to a new `docs/test_guards.md`. Junction paths are no longer written as markdown links, and the Home Assistant compatibility ledger pointer is added. No code or test changes.

### Changed

- **Tests that will stop you**: 35 rows grouped into 24, each `Add or change this | This fails | Do this`; the section shrinks from 1,607 to 679 words. The heading drops "and why they exist", and the section ends with the instruction to add a new guard's row here and its rationale to `docs/test_guards.md`. The table moved from `Test | Guards | Why it exists` to the standard three columns; tests guarding the same change share a row, and the two vacuity guards (`test_total_state_class_sweep_is_not_vacuous`, `test_unrecorded_attribute_sweep_is_not_vacuous`) are recorded in `docs/test_guards.md` only.
- **Guard tests added to the table**: 10 tests that fail on an ordinary change (adding, changing or removing an entity, action, translation, repair issue, option or write) and were not listed. Their docstrings are recorded as rationale in `docs/test_guards.md`.
- **Junction links**: 9 markdown links to `.shared/` and `.notes/` converted to inline code. `AGENTS.md` is committed to the public repository, where those junctions do not exist, so the links were broken for GitHub readers.
- **Compatibility ledger pointer**: the mandatory block pointing to `docs/ha_compatibility.md` added after the entity inventory pointer.

### Added

- **`docs/test_guards.md`**: rationale for every guard test in the table, in two sections: the former rationale column copied verbatim, and the docstrings of the tests added to the table.

### Notes

- **Source**: `agents_md_align` run of 2026-09-23 (`shared/SharedNotes/prompts/prompt_run_logs/agents_md_align/agents_md_align_20260923_1638.md`).

## [1.2.3-dev10] - 2026-09-23 - Compatibility: Minimum Home Assistant 2025.2.0 and Python 3.13 Floor

### Summary

The minimum supported Home Assistant version rises from 2024.6.0 to 2025.2.0. Home Assistant 2025.2.0 is the first release that requires Python 3.13, so this change makes Python 3.13 the minimum runtime. No integration code changes.

### Changed, breaking

- **Minimum Home Assistant version**: `hacs.json` `homeassistant` raised from `2024.6.0` to `2025.2.0`. HACS treats this key as the minimum required Home Assistant version, so installations on earlier releases are not offered this version.
- **README requirements**: minimum Home Assistant `2025.2`, minimum Python `3.13+`.

### Documentation

- **`docs/ha_compatibility.md`**: Minimum, Enforced-by and Python rows updated to 2025.2.0 and Python 3.13; the planned-floor milestone removed.

### Notes

- **Rationale**: the previous floor implied Python 3.12 (Home Assistant 2024.6 to 2025.1), which was verified by compilation only. Tests run on Python 3.14, Ruff targets `py313`, and `pyproject.toml` declares `requires-python >=3.13`. The new floor makes the declared, linted and packaged Python minimums agree.
- **Impact**: Home Assistant public analytics (2026-09-23, 687,049 opted-in installations) place 4.6% of installations below 2025.2.0.
- **Functional floor unchanged**: the features the code depends on predate 2025.2.0, and `_compat.py` is unaffected because its branches detect 2026.8 device-registry features. The cross-project rationale is in `ha_minimum_version_matrix.md` §6 and §7.5.

## [1.2.3-dev9] - 2026-09-08 - Uptime Reconciliation: Startup Anchor Reconciliation and Storage Store Migration

### Summary

The boot-time latches held a stale anchor indefinitely after a reboot Home Assistant did not observe. The development instance showed it while this was written: `entry.data` held `last_system_uptime` = **61** against a live counter of **213,412**, so the reset comparison `live < stored - UPTIME_REBOOT_MARGIN` demanded a reading below 31 seconds and could never fire again. The router had rebooted two days earlier; the Uptime sensor read three weeks, and Connection Uptime read two.

**The cause was where the counter was persisted, not how it was compared.** `entry.data` is written only when a latch happens, so the stored counter froze one poll after a boot and stayed frozen. It now lives in a `Store` written on an interval, and each latch reconciles against it on the first poll after a restart.

### Added

- **A store-backed reconciliation at startup**, with the family's shared names: `async_load_stored_uptime`, `_apply_uptime`, `_apply_runtime_uptime`, `_reconcile_startup_uptime`, `_shortfall_test`, `_cold_start_implausible`, `_check_anchor_plausible`, `_derived_boot`, `_record_drift_sample`, `_drift_rate`, `_finish_startup`, `_log_reconciliation`, `_latch_boot_time`, `_maybe_persist_counter`, `_write_counter`, and the `uptime_diagnostics` / `uptime_state` properties. Awaited in `async_setup_entry` before the background initialization task, and never raising: an unreadable store resolves to "nothing learned".
- **Per-installation drift measurement for the counters that are clocks**, from consecutive polls, with duration-weighted accumulators persisted across restarts, a thirty-day cap, and the anchor derived as `now - counter / (1 - rate)`. **This device does not drift** — measured 0.00% over eleven minutes against the reference ZTE MC7010's 4.34% — and the machinery ships anyway, because the rate is a property of the hardware in front of the user rather than of the model.
- **The drift picture on Integration Health and in the diagnostics download**: `drift_rate_pct`, `drift_rate_min_pct`, `drift_rate_max_pct`, `drift_intervals`, `drift_measured_seconds`, `drift_deficit_seconds`, plus an `uptime` block carrying all three latches' state. Every constant in the latch was set from one device on a sibling project; without this a field report carries no rate at all.
- **`tests/fixtures/huawei_reconnect_trace.json`** — a real WAN reconnect, sampled either side of the press.

### Changed

- **Differentiated counter handling**: The three counters (`uptime`, `CurrentConnectTime`, and `TotalConnectTime`) are handled according to their distinct physical semantics rather than identically. `device_information.uptime` and `CurrentConnectTime` advance whenever they exist: a dropped link ends the session and resets the session counter rather than freezing it, so within one session it tracks wall time exactly — 9 s to 216 s over 207 s of wall in the captured reconnect. Both carry the full mechanism. **`TotalConnectTime` stops whenever the session is down**: the same reconnect cost it exactly the 2.3 s the link was out, and it has lost 3.8 hours to accumulated downtime since April. Legitimate downtime makes it under-run wall time with nothing wrong, so it carries a floor rule instead — it moves backwards only on a statistics clear.
- **The counter no longer round-trips through `entry.data`.** `last_system_uptime`, `last_conn_uptime` and `last_total_conn_time` are dropped from the entry at the first latch and never read again. The anchors stay there, where the sensors' restore path expects them.
- **The three latches became `_UptimeLatch` objects**, one per counter, holding the anchor, the last reading, the stored record and the accumulators. Nothing is shared between them: their counters reset on different events, so a rate or a stored counter borrowed from one is evidence about a different question. The six long-standing attribute names remain as views onto that state, so the platforms, the diagnostic scripts and the suite are untouched.

### Fixed

- **A reboot inside a Home Assistant gap is detected.** The shortfall test asks whether the counter continued across the gap at this device's own rate, with a margin of `max(300 s, 2% of the gap)`.
- **An anchor that has *become* wrong is corrected without a restart**, by a plausibility check on every poll against the counter's own measured rate.

### Tests

- **1055 → 1115.** A new `tests/test_uptime_latch.py` drives a simulated three-counter router whose rate is a parameter, so "no false alarm across a simulated month at 12% drift" is assertable offline. The drift sweep runs at 0%, 4.34%, 8%, 12% and −2% — rates above `PLAUSIBILITY_TOLERANCE` included, because a suite stopping at the rate it measured passed a defective build on the reference project.
- **The defect was written as a test first and failed against the unmodified coordinator**, reproducing the live instance: stored counter 61, live 213,412, a nineteen-day-old anchor.
- **Five existing tests asserted the old behaviour and were repointed, not weakened.** Three were predicted by the cross-project item: the counter restore from `entry.data` (now inverted, and the guard against wiring it back in), a naive stored timestamp in a fixture (the coordinator only ever writes aware values, and a naive one raises on subtraction), and two margin cases that reached the running comparison only because no startup path existed to take.

### Verified

- **Eighteen mutations across the new decision points, all eighteen caught**, each run under a timeout with a checksummed restore on every exit path. Three survived the first pass and were genuine gaps in the new tests: nothing exercised `_drift_rate`'s own refusal for a pausing counter independently of the accumulator guard that makes it moot, and nothing exercised the shortfall margin — neither its proportional term nor its floor — so a restart inside the margin would have re-latched with the suite green. All three now have cases.
- **Full Validation**: Full validation green via `.workbench/run_task.py`: 1115 tests at 100% line and branch coverage, mypy strict, Ruff, hassfest, the sweeps, and the hardware and diagnostics checks.

### Notes

- **The reconnect was pressed deliberately, with the owner's agreement, to settle one question.** Whether `TotalConnectTime` pauses or keeps counting while the link is down could not be answered by reading, and it decides whether the restart comparison for that counter is a floor test or a rate test. A 2.3-second outage cost the counter 2.3 seconds.
- **Whether the cumulative counter resets on anything other than a statistics clear is not measured.** The floor rule is safe either way — a counter that pauses still never moves backwards — and the design does not depend on the answer.
- **Routine Complexity**: `_async_update_data` is 17 against the family target of 20; the project maximum is `api.get_data` at 16, unchanged.

---

## [1.2.3-dev8] - 2026-09-08 - Documentation: Project Complexity and Health Scorecard Tracking

### Added

- **`docs/project_complexity.md` architectural health scorecard**: Added a tracked project scorecard documenting current structural complexity metrics, including PlayFaster Health Index score, unmasked McCabe cyclomatic complexity ($V(G)$), routine statement length distributions, module sizes, entity platform declarative efficiency, test surface, and code suppressions.

---

## [1.2.3-dev7] - 2026-09-08 - Architecture & Refactoring: Latch Consolidation and Coordinator Complexity Reduction

### Summary

`coordinator._async_update_data` scored 25 against Ruff's `max-complexity = 25` ceiling, passing it with nothing to spare and failing the family target of 20. It is now **16**. One extraction did it: the three uptime reboot-detection latches were textually near-identical, and collapsing them into a single helper called three times removed ten points. No rule changed — every branch moved verbatim, and the three latches keep the independent state their differing reset semantics require.

**Reaching the target without touching the latch code was measured impossible.** Extracting the two hold-last-known-values preambles, the hardware-metadata block and the recovery block together — four extractions, three of them larger in diff — leaves the function at 21.

### Changed

- **Coordinator complexity reduction**: Reduced `coordinator._async_update_data` cyclomatic complexity from 25 to 16 by consolidating the three latch blocks for `system_boot_time`, `conn_start_time`, and `total_conn_start_time` into a single helper (`_apply_uptime`, complexity 4). The parse guard, the negative-reading rejection, the reboot-margin comparison and the `entry.data` write are unchanged; the three call sites keep their own state, so no latch can move another.
- **The three per-latch debug messages become one parameterized message.** `"%s: System boot time latched: %s"` and its two siblings are now `"%s: %s latched: %s"` with the label as an argument. The rendered line is byte-identical, which is what the existing assertions on `caplog.text` check.

### Tests

- **1037 → 1055.** Eighteen added, all parameterized over the three latches. Nine characterize branches the suite executed but asserted nothing about: a missing, unparsable or negative reading holds the latched timestamp **and** leaves the last-seen counter at the last value the router actually reported; and a drop one second inside `UPTIME_REBOOT_MARGIN` is jitter rather than a reboot. All nine were written first and required to pass against the unmodified function.
- **Six close two genuine coverage gaps found by mutation**, both pre-existing and neither introduced here. Nothing asserted the latched instant is truncated to the second — every other latch test freezes `now()` on a whole second, so the truncation was invisible to all of them — and nothing asserted the last-seen counter reaches `entry.data`, only that `async_update_entry` had been called at all. A payload carrying the timestamp and not the counter satisfied every test that existed, and restores a boot time the next session has no way to check for staleness.

### Verified

- **Six mutations applied to `_apply_uptime`, all six caught**, each file restored to its pre-mutation checksum and each run under a timeout. Two survived the first pass — the microsecond truncation and the counter write — and both survived the full 1049-test suite, not merely a filtered selection; the tests above were written for them and re-mutation confirms both now fail.
- **Complexity Measurement**: Measured with `ruff check --select C901 --config "lint.mccabe.max-complexity=1" custom_components/`, which reports every function rather than only those over the ceiling.

### Notes

- **The project maximum is now `api.get_data` at 16**, with `_compute_health` 14, `diagnostics._sanitize` 13, `binary_sensor.is_on` 13 and `api._fetch` 13 behind it. All are under the target and none is touched here.
- **`_hold_last_values` was not extracted, unlike `zte_router_5g`.** ZTE's three call sites opened with a textually identical preamble, which is what made that extraction verbatim and therefore safe. The two here differ in format string and argument list — one names the cause, the other carries the exception — so every available unification either rewrites a log line or moves `update_health` ahead of its own warning. Recorded as a permitted difference in the cross-project item.
- **This extraction is the seam `fix_uptime_timestamp_gets_stuck.md` needs**, not an obstacle to it: that item requires the drift-corrected anchor to go through one shared helper, and there is now one place where the anchor is computed instead of three.
- **Zero Suppressions**: The project carries no `# noqa: C901` suppression, before or after.

---

## [1.2.3-dev6] - 2026-09-07 - Device Architecture: Inherited Device Info Standard and Registry Sweep Guard

### Summary

Home Assistant does not require `device_info`. An entity registered without it belongs to the config entry and to no device — present in the entity list, counted in the integration's total, shown on none of the six sub-device cards, and visible only to someone adding the cards up. Seven platform bases each declared the property here. None was wrong; in `zte_router_5g` the same shape put ten copies across six modules and the eleventh class was written without one, which reached users. This closes both halves of the cross-project item: one inherited implementation, and a sweep over live entities that reports a class bypassing it.

**No deviceless entity existed in this integration.** Measured, not assumed: all 161 live entities resolve a device with identifiers, across all six sub-devices.

### Added

- **`helpers.HuaweiDeviceEntity`** — the single `device_info` implementation. It resolves the sub-device from `entity_description.group`, or from a class-level `_device_group` where a platform has no description. The contract it depends on but does not create — `coordinator`, and one of the two group sources — is declared as annotations, so a class inheriting it without either fails type checking rather than failing at first state write.
- **`test_every_live_entity_belongs_to_a_device`** in `tests/test_entity_hygiene.py`. Swept over live entities from a real setup with disabled-by-default entities forced on, asserting each reports a device with non-empty `identifiers`.
- **`test_device_info_is_declared_once`**, over all seven platform modules. The sweep catches the omission; this stops it being available.

### Changed

- **All seven platform bases inherit the mixin and declare nothing.** `HuaweiBinarySensor`, `HuaweiButton`, `HuaweiPollingInterval`, `HuaweiRouterSelect`, `HuaweiRouterSensor`, `HuaweiSwitch` and `HuaweiRouterDeviceTracker`. The now-dead `self._group = description.group` assignments in `binary_sensor.py`, `number.py` and `switch.py` are removed, along with the `build_device_info` and `DeviceInfo` imports the platforms no longer use.
- **`device_tracker` is included rather than exempted.** It is the one platform creating entities dynamically, one per discovered client, and so the one where a deviceless entity would be least visible. It sets `_device_group = "clients"`; clients remain entities on the Clients sub-device rather than devices of their own, which is the precondition for the `stale-devices` exemption in `quality_scale.yaml`.
- **The `type: ignore[misc]` for the `@final` override moves to the class statement**, which is where strict mypy reports a final override once the property is inherited. Verified against mypy rather than assumed; `warn_unused_ignores` confirms it is still doing work. Its allow-list reason is amended to say the override now arrives by inheritance.

### Tests

- **1037 passing, coverage 100.00% line and branch.** Both branches of the group resolution are exercised — `device_tracker` covers `_device_group`, the other six cover the description path.
- **The sweep was mutation-checked, twice.** Replacing the shared property with one returning `None` failed it naming 27 classes. That mutation also revealed a gap the plan had not anticipated: with `device_info` returning `None`, `ScannerEntity` does not register at all, so the two trackers were **not** among the 27 — the entity count fell from 161 to 159 and the count floor of 150 would not have seen it. The sweep now asserts the `device_tracker` platform is present, and that assertion was itself mutation-checked by clearing `_device_group` alone.
- **The count floor is 150 against a measured 161**, matching the reasoning already written out for the Section 14 runtime sweep rather than a token value.
- **Scoped mutation testing: 1769 mutants, 238 survivors, and none in `HuaweiDeviceEntity`.** Every mutant of the new property and its group resolution was killed. The `helpers.py` survivors are all in pre-existing parsing functions, and the one in `build_device_info` mutates `cast(dict[str, Any], info)` to `cast(None, info)` — `typing.cast` is a runtime no-op whatever its first argument, so no test can kill it. Against the recorded 2026-08-15 baseline of 1633 mutants and 231 survivors, the deltas are attributable to three weeks of intervening work rather than to this change.

### Refactored

- **`_live_entities` and its three dependencies move to `tests/conftest.py`** — the autouse `_enable_custom_integrations`, the `live_entry` fixture and `SWEEP_DATA`. Two files need them now, and none works without the others: without the autouse fixture `async_setup` answers "Integration not found", and without `live_entry`'s schema version HA refuses the entry. `tests/test_recorder_runtime.py` imports them and its four sweeps are unchanged.

### Documentation

- **`docs/DEVELOPMENT.md`** gains a pitfall entry: a device tracker without `device_info` is not registered at all, so it disappears rather than reporting as deviceless. Measured, and the reason the sweep asserts the platform is present.
- **Two citations repointed.** The allow-list reason and the `quality_scale.yaml` `stale-devices` comment both named `docs/ha_compatibility.md` as holding the record of the tracker override. The record is in the cross-project matrix `ha_minimum_version_matrix.md` §3.1; they now say so. Nothing was added to `ha_compatibility.md` — `@final` has no deprecation or removal version, so it does not belong in a deprecation ledger.
- **`AGENTS.md`** — the sub-device section, the entity-pattern block and the key-helpers list say entities inherit the mixin rather than calling `build_device_info` per platform, and both new tests are in the test register.

### Verified

- **Mypy Strict Clean**: Strict mypy clean across 16 source files, with one suppression in `device_tracker.py` and none in `helpers.py`.
- **Device Info Invariance**: The twenty existing `entity.device_info` call sites across ten test files are unaffected; the property still resolves through the MRO.
- **Regression Proofs**: Both new tests were run **before** the code change: the sweep passed, confirming nothing was broken here, and `test_device_info_is_declared_once` failed naming all seven bases.

## [1.2.3-dev5] - 2026-09-07 - Test Infrastructure: Coverage Shortfall Reporting and Entity Resolution Branch Coverage

### Summary

The shared `Show: Results Summary` task reported Pytest as green while coverage was failing at 99.90%. One report file carries both verdicts and only one row read it, so the row matched " passed", found it, and never inspected the coverage result two lines above. A second row now reads the same file for the coverage outcome, and the three statements that were uncovered — the branch recording an entity description that throws — are tested.

### Fixed

- **`Show: Results Summary` now reports a coverage shortfall.** A `Pytest Coverage` row reads `.reports/pytest_coverage.txt` for `% reached`, which appears only on success: a failure prints `100.0% not reached`, so the substring cannot match and the row goes red without hard-coding a percentage that `fail_under` might change. Added to both summary tasks — `Show: Results Summary` and `Show: Results Summary (Fix and Validate)` — since two rollups disagreeing about the same file is the defect in a different place. **Edited in `dev-workbench/workbench/tasks.json` and synced**, never in the project clone.
- **The existing `Pytest` row is unchanged.** It answers whether the tests passed, which is a different question; removing it would let a coverage shortfall mask a genuine test failure.

### Tests

- **1035 passing, coverage 100.00%**, up from 1033 and 99.90%.
- **`diagnostics.py` is at 100%**, from 98%. The uncovered statements were the `except` in `_entity_resolution` that records a description whose `value_fn` raises — the one outcome in that block reporting a defect on this integration's side rather than the firmware's, and the one an unfamiliar payload shape would provoke. Two tests cover it: the key is recorded with its exception class, and one raising description does not cost the rest of the map.

### Documentation

- **`AGENTS.md`** gains a section on `scripts/diag_check.py` beside the hardware-check one, carrying the rule that governs sweeps: never call through `_execute_with_retry`, with the measurement behind it. Also records that a probe publishes names and counts but never values, that an excluded endpoint must state its reason, and that widening the stability tolerance narrows what the check can catch.
- **`docs/huawei_how_to_access.md`** — the `Readable, never reviewed` table now carries measured results for the five endpoints the probe added, and the not-supported section records that the list is measured on every download. **`sms.config` answers the question that table was carrying, in the negative**: 16 keys, 14 populated, and no character limit among them, so the outgoing SMS ceilings taken from the router's web interface stand. `smscharlang` and `smsisusepdu` bear on GSM-7 versus UCS-2 selection and are worth a separate look.
- **`docs/DEVELOPMENT.md`** — `diagnostics.py` added to the core-file list, which had never named it, and a `Scripts (scripts/)` subsection covering all three scripts.
- **`README.md`** — a compatibility-section note inviting owners of other models to share a diagnostics download, aligned to the `zte_router_5g` wording and corrected where the two projects differ: this integration probes a fixed set of endpoints rather than mining parameter names, and the download completes in under two seconds on the reference device, so the duration warning that entry needs was dropped rather than restated.

### Verified

- **The new row was verified failing before it was verified passing.** Against the 99.90% state it reported `✖ Pytest Coverage`; after the gap was closed, `✔ Required test coverage of 100.0% reached. Total coverage: 100.00%`. A check that has only ever passed is not evidence.
- **Workbench Verification**: Run through `python3 .workbench/run_task.py`, not ad-hoc, so the `.reports/` artefact the row reads is the one the task produced.

### Known

- **A failing coverage row prints an unhelpful detail.** `chk` falls back to the file's last line, and the coverage task appends its `Coverage exclusions:` note after pytest's output, so a shortfall shows that line rather than `FAIL Required test coverage`. The red mark itself is correct and unambiguous. Not changed, because `chk`'s fallback is generic to every row in the summary.

## [1.2.3-dev4] - 2026-09-07 - Diagnostics: Session Churn Elimination and 46-Endpoint Probe Expansion

### Summary

The unpolled-endpoint probe added in `[1.2.3-dev3]` called each endpoint through `_execute_with_retry`, which re-logs in on `ResponseErrorLoginRequiredException`. `huawei-lte-api` raises that exception for `100003` and no other code, and `100003` is a refusal on this firmware rather than an expiry — so every refused endpoint cost a logout and a login, and a full sweep left the router refusing connections part way through. The probe now runs on one established session, and the deferred items from that entry are closed.

### Fixed

- **The probe no longer provokes session churn.** Calls go directly to the client on a single session established once for the sweep. A refusal is the finding the probe exists to record, so nothing about one should trigger session recovery.

### Added

- **Five endpoints from the survey's `Readable, never reviewed` table**, which `docs/huawei_how_to_access.md` names as where the next person should start: `diagnosis.time_reboot`, `security.get_firewall_switch`, `led.appctrlled`, `online_update.status` and `sms.config`. The probe set is now 46.
- **`PROBES_EXCLUDED`**, naming endpoints deliberately absent and why, so none is added back blind. Three entries: `system.onlinestate`, and the two `diagnosis` calls that make the router *perform* a network operation rather than report one.
- **Seven unit tests for `probe_diagnostic_endpoints`** — one login for the whole sweep, a refusal carrying the router's code, one failure never stopping the sweep, key names published without values, a scalar answer reporting its type, and both list invariants.

### Removed

- **The `system_onlinestate` probe.** The endpoint returns a list and `huawei-lte-api` calls `.get()` on it, raising `AttributeError` inside the library. Probing it would report a library defect as a property of the router.

### Changed

- **Two stale test expectations corrected** — the `diag_check.py` fixture predated the `probes` key, and the probe's broad `except` needed its reason recorded in `ALLOWED_SUPPRESSIONS`.
- **`diag_check.py` tolerates two more values that move between runs**: `nrrank`, a radio measurement, and an endpoint's `populated` count, which changes when a radio field blanks. The outcome, type, key count and key names beside them do not move and are still compared.

### Tests

- **Full Suite Passing**: 1033 passing, none failing. The two failures carried by `[1.2.3-dev3]` are closed.

### Verified

- **On the reference H165-383, 2026-09-07.** `diag_check.py` **34/34 on two consecutive runs**, `--sabotage` **8/8**, `hardware_check.py` **8/8** with the corrected banner.
- **The sweep now returns 31 answered and 15 refused, with no failure outside the router's own answer.** Before the fix the same sweep produced ten `HuaweiConnectionError` artefacts and left the next run unable to connect at all. Every refusal carries the router's code: eleven `100002`, four `100003`.
- **A download taken from Home Assistant itself matches the one `diag_check.py` produces** — same eight top-level keys, same 46 probes with the same outcomes, same 26 endpoints, same 119/124 and 10/10 entity resolution. The script builds its own coordinator, so agreement is what shows it exercises the real path.
- **Redaction checked on the Home Assistant download**: host tokenized, password redacted, no raw MAC, and the three IPv4-shaped strings are firmware and OS version numbers rather than addresses. The probe block publishes 271 key names and no values.

### Notes

- **`global_.module_switch` answers 94 keys**, the largest capability block on the device, and `sms.config` answers 16 — the block the survey flagged as most likely to carry the outgoing SMS length ceilings currently taken from the router's web interface rather than the API. Neither is read by any entity; both are now visible in a download.
- **No probe on this device answered with an empty block, and none returned a non-mapping.** Those two signals are quiet on hardware this integration already supports, which is what they are for.

## [1.2.3-dev3] - 2026-09-07 - Diagnostics: Diagnostic Download Evidence, Rejection Capture, and Probe Expansion

### Summary

The diagnostics download previously carried the coordinator's last payload and nothing about what the router refused, so a report from an unfamiliar Huawei model could not be read: an endpoint missing from `data` might have been refused, skipped at the fetch deadline, or swallowed by a handler, and all three looked identical. Four blocks now answer that — what was rejected, what each endpoint served, which entity descriptions the payload populates, and what the router does with the endpoints this integration never polls.

**Work is paused mid-task and is not complete.** Two tests fail, the probe still uses the retry wrapper it must not use, and the probe list has not been reconciled against the endpoint survey in `docs/huawei_how_to_access.md`. The remaining items are listed under **Deferred**.

### Added

- **`last_rejection` in the download.** The response behind a failure, held on the API client, bounded to the most recent, cleared before each poll, and published through the existing sanitizer. Carries the router's own error code where it gave one and the exception class where it did not. Recorded at five sites — the expiry classification in `_execute_with_retry` and all four per-endpoint handlers in `get_data`, **including the two that log and continue without raising**, which is where an absence previously became untraceable.
- **`endpoints` in the download.** Every endpoint of the most recent poll, as `answered`, `refused` with the router's code, `expired`, `unavailable`, or `skipped` at the fetch deadline. An answered entry also carries the returned type, the key count and how many of those keys hold a value — `answered` alone cannot separate a full block from a polite empty one, which is the common case on unfamiliar firmware.
- **`entity_resolution` in the download.** Each of the 134 description-driven entities evaluated against the live payload and reported as resolved, `no_value`, or `raised`. A description whose `value_fn` throws is a defect in this integration and was previously invisible — the entity simply showed nothing.
- **`probes` in the download.** Forty-two endpoints this integration does not poll, called once per download and recorded in the same vocabulary. Reads only, no arguments, key names and counts but never values.
- **`scripts/diag_check.py`**, and the **Hardware: Check Diagnostics Download** task that has been present in the shared `tasks.json` and skipped in this project until now. Builds a real coordinator against the router, calls the real `async_get_config_entry_diagnostics`, asserts over the produced file, and runs twice to diff. `--sabotage` ends the session mid-poll so a real expiry is classified by real firmware.

### Fixed

- **`hardware_check.py` reported a passing run as a failure.** It printed `All 8 checks passed.` while the shared `Show: Results Summary` task greps every project's `hardware_check.txt` for `Hardware check: PASSED`. Now prints `zte_router_5g`'s wording verbatim, with the banner in the script rather than the task because `tee >(...)` reports `tee`'s exit status.
- **`login.authenticated` renamed to `username_configured`.** A live download read `"result": "ok"` beside `"authenticated": false` on an entry configured without a username, which reads as a failed login to anyone who did not write the code.

### Tests

- **Test Results**: 1024 passing, **2 failing**: `test_a_complete_document_passes_the_shape_check` (the fixture predates the `probes` key) and `test_every_suppression_is_on_the_reviewed_allow_list` (`api.py:653` needs its reason recorded). Both are stale expectations against this entry's own changes.
- **New Test Coverage**: New: `tests/test_diagnostic_capture.py` on the captures, `tests/test_diagnostics_artefact.py` asserting on the produced file rather than the producer, and `tests/test_diag_check_stability.py` on the script's own judgement.

### Verified

- **On the reference H165-383, 2026-09-07.** `diag_check.py` 28/28 twice; `--sabotage` 8/8 three times, classifying the induced loss as `expired` each time.
- **`voice_busy` returns the string `Idle`, not a mapping** — found by the new type field, and previously unrecorded anywhere.
- **`device_signal` answers 55 keys with 41 populated** on a device considered fully supported, which is the "answered but not really" case the counts exist to expose.
- **A 42-endpoint sweep through `_execute_with_retry` provoked enough logout/login churn to leave the router refusing connections.** The same 42 calls on one session without the wrapper completed in about 900 ms with every endpoint returning an outcome.

### Notes

- **`100003` costs an extra login, and is a refusal rather than an expiry here.** Measured: `100003` → 2 logins through `_execute_with_retry`, `100002` → 1, a good read → 1. The library raises `ResponseErrorLoginRequiredException` for `100003` and no other code, so the `isinstance` test in that method fires on it alone and re-logs in before the code list is consulted. The mechanism is recorded in `docs/huawei_how_to_access.md`, whose Authentication section already warned that bulk sweeps produce false `100003` results — this entry explains why.
- **`system.onlinestate` cannot be probed.** The endpoint returns a list and `huawei-lte-api` calls `.get()` on it, raising `AttributeError` inside the library.

### Declined

- **`device_basic_information` was not added to the poll.** Called on the reference device it returns seven keys, of which `devicename`, `spreadname_en` and `spreadname_zh` duplicate `device_information` and `classify` duplicates `monitoring_status`. It would populate no entity and cost a round trip every cycle. `docs/huawei_how_to_access.md` had already reached this conclusion in its endpoint survey.
- **The `100003` classification in `api.py` was not changed.** No polled endpoint returns it, so normal operation is unaffected, and the code is ambiguous: on firmware where a lapsed session answers `100003` to everything, the present retry is correct.

### Deferred

- **Single Session Requirement**: The probe must call on one session **without** `_execute_with_retry`; it currently does not, and that is the cause of the churn measured above.
- **Test Failures**: The two failing tests.
- **Probe List Reconciliation**: Reconciling the probe list against the **Readable, never reviewed** table in `docs/huawei_how_to_access.md`, which names `diagnosis.time_reboot`, `security.get_firewall_switch`, `diagnosis.diagnose_ping` and `led.appctrlled` and is where the survey said to start.
- **Online State Probe**: Dropping or guarding the `system_onlinestate` probe.
- **Unit Test Suite**: Unit tests for `probe_diagnostic_endpoints`.
- **Cross-Project Status Cell**: The cross-project status cell in `improve_diagnostics_on_bad_payload_data.md`, which describes the capture alone and not the three blocks added since.

## [1.2.3-dev2] - 2026-09-07 - CI & Documentation: Zizmor Toolchain Bump and Data Source Guidance

### Bumps

- **Validate Bump**: Update `zizmor` from 1.29.0 to 1.30.0

### Changed

- **README**: Added a note to `README.md` to clarify that the integrations data use sensors come directly from the router, and are not independent. Included a pointer towards a `Utility Meter` helper if a separate independent data tracker, that would be immune to router resets or changes, is required.

## [1.2.3-dev1] - 2026-09-07 - CI & Tooling: Ruff and PHACC Updates, Consolidated Validation Runner

### Bumps

- **Validate Bump**: Update `ruff` from 0.16.3 to 0.16.5
- **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.357 to 0.13.364

### Changed

- **Shared Local CI**: Updated `tasks.json` shared internal CI to run all fixes and validations as a single operation, with an end summary.
- **Changelog(s)**: Updated `CHANGELOG.md` and `docs/changelog_local.md` for clarity and readability (removed verbiage, internal/CI notes in user changelog etc.)

## [1.2.2] - 2026-08-26 - Release: Reauthentication Repair Flow and Default SMS Storage Monitoring

Routine maintenance update refining Repair notifications with no changes to daily operation; safe to skip until you are next updating integrations.

### Summary

- **Reauthentication Repair Flow**: Clicking the Fix button on an authentication failure Repair now directly opens the reauthentication dialog so you can update your router credentials immediately.
- **SMS Storage Full Sensor Enabled by Default**: The SMS Storage Full binary sensor is now enabled by default on new setups, making inbox capacity issues immediately visible for dashboards and alerts.

### Fixed

- **Authentication Failure Repair Fix Flow**: Added an interactive fix flow to the `auth_failed` Repair card. Submitting the fix now launches the integration's reauthentication dialog directly, resolving an issue where the Fix button dismissed the notification card without updating the stored credentials.

### Changed

- **SMS Storage Full Entity Default**: Enabled `binary_sensor.*_sms_storage_full` by default on new setups so full router SMS storage states are automatically tracked without requiring manual entity activation.
- **Repairs Reference Documentation**: Updated the Repairs documentation, separating persistent Repairs (`auth_failed`, `conn_error`) from transient errors.

### Under the hood

- **Test Suite & Schema Coverage**: Expanded test coverage across repair flows and validation schemas to maintain 100% line and branch coverage.

## [1.2.2-dev7] - 2026-08-26 - Linting: Test Import Exclusions

### Summary

Reconciled test suite import conventions against newly adopted Home Assistant Core Ruff lint rules (`ICN001` and `TID251`).

### Changed

- **Test Internal Import Exclusion (`TID251`)**: Added `TID251` to `per-file-ignores` for `tests/**` in synced `pyproject.toml`, allowing test suites to import shared fixtures and helpers (`from .conftest import MockResponse`, `from tests.conftest import MockConfigEntry`) while maintaining the strict ban on production code (`custom_components/`) importing test packages.

## [1.2.2-dev6] - 2026-08-26 - Documentation: README Repairs and Health Section Alignment

### Summary

Standardized the Repairs section in `README.md` into a 4-condition classification matrix, corrected the Integration Health automation note regarding firmware drift, and removed legacy references to SMS storage from the Repairs narrative.

### Changed

- **Standardized Repairs Classification Matrix**: Replaced the Repairs table with a structured 4-condition matrix detailing the detected condition, reporting surface, and actionable user steps across `auth_failed`, `conn_error`, transient glitches, and firmware schema drift.
- **Corrected Integration Health Automation Note**: Fixed line 1382 in `README.md` to remove the stale claim that firmware drift raises a Repair, aligning with ZTE.
- **Decoupled SMS Storage from Repairs Context**: Removed legacy narrative mentions of SMS Storage Full from the Repairs section.

## [1.2.2-dev5] - 2026-08-26 - Repairs & Storage: Reauthentication Repair Flow and Default SMS Storage Monitoring

### Summary

`auth_failed` was raised as fixable while the project shipped no `repairs` platform, so its Fix button dismissed the card instead of reaching reauth. `repairs.py` closes that, and the SMS Storage Full sensor is now on by default.

### Fixed

- **The `auth_failed` Fix button did not reach the reauth flow.** Home Assistant resolves a fixable issue through the integration's `repairs` platform and substitutes `ConfirmRepairFlow` when there is none — an empty confirm form that deletes the issue on submit. The button appeared, worked, and left the credentials rejected; `README.md` described it as opening a reauthentication dialog, which it did not. `repairs.py` now returns a flow whose confirm step calls `entry.async_start_reauth`. The entry is read from the issue's `data` rather than parsed out of the id, because the id format differs across the family and an entry id containing an underscore makes either parse ambiguous.

- **`auth_failed` carried both a `description` and, once the flow was added, a `fix_flow`.** `hassfest` declares the two `vol.Exclusive` under a `fixable` group, so an issue takes a `title` and exactly one of them; a fixable issue renders its prose in the flow's step. The description moved to `fix_flow.step.confirm.description`.

- **`test_every_repair_issue_has_title_and_description` required the shape `hassfest` rejects**, asserting both fields for every key. A sweep demanding that cannot pass alongside validation. Replaced by `test_every_repair_issue_has_title_and_rendered_text`, which asserts a `title`, then exactly one of the two, then a description on every `fix_flow` step.

### Changed

- **`binary_sensor.*_sms_storage_full` is enabled by default.** Closes the local task raised on 2026-08-26. The condition is reported by nothing else: `coordinator.py` never adds it to the health `issues` list, which is correct under `dev_standards` §19 — Section 19 reports whether the integration's data can be trusted, and a full store is the device's state, published accurately. With the entity disabled the condition was invisible. The argument against was that most diagnostics here are opt-in; it does not hold for the sole reporter of a condition. Matches `zte_router_5g` as of `[3.3.4-dev18]`.

### Added

- **`tests/test_repairs.py`**, three tests. `test_the_fix_flow_is_ours_not_the_confirm_fallback` asserts the concrete flow type, so removing the module fails rather than silently downgrading; the others cover the reauth hand-off and an entry deleted while the card is open — reachable because the repair is `is_persistent`.
- **`test_the_fixable_repair_is_the_one_with_a_fix_flow`**, pairing the translation shapes against what the code raises. A `fix_flow` on a non-fixable issue is unreachable text; a fixable issue without one gets the substituted flow.

### Tests

- **Test Count**: 919 → **924**. 100% line and branch, `repairs.py` included.

### Verified

- **Four mutations**, each restored by checksum: a `description` added beside the `fix_flow`, a `fix_flow` step stripped of its description, the `fix_flow` removed from the fixable repair, and `async_start_reauth` replaced with `pass`. All four failed the guards.
- **Static Validation**: `hassfest`: **Invalid integrations: 0**. `mypy` and `ruff` clean. Sensor manifest re-synced for the enabled-default change.

### Records

- **Cross-Project Matrix**: `x_project/repair_set_alignment.md` — this project's cell moves from `PENDING` (re-opened 2026-08-25) to `DONE`.

## [1.2.2-dev4] - 2026-08-26 - Repairs Platform: Issue Tracking Identifier Removal from Docstrings

### Summary

`repairs.py` cited a cross-project issue file in its module docstring. The citation is removed; the reasoning it introduced is unchanged.

### Removed

- **The `x_project/repair_set_alignment.md` reference in `repairs.py`.** A queue identifier is a transient tracking artefact and has no place in shipped code: it points at a register the reader has no reason to hold, and it outlives the item it names. The docstring still explains why the module exists — Home Assistant substitutes `ConfirmRepairFlow` for a fixable issue whose integration ships no repairs platform, and that flow's Fix button dismisses the card without acting.

### Notes

- **Not verified in this pass.** The devcontainer was not running; the change is a docstring edit with no executable content. `zte_router_5g` carried the identical line and was removed in the same sweep, recorded there as `[3.3.4-dev20]`.

## [1.2.2-dev3] - 2026-08-26 - Documentation: Comprehensive Changelog Readability and Header Standardization

### Summary

Documentation pass across `docs/changelog_local.md`. Standardized section headers into scannable 3–10 word noun phrases, added opening `### Summary` orientation blocks across all historical entries, and synchronized Table of Contents anchor links.

Documentation only. No code, no tests, no entity changes.

### Changed

- **Standardized Section Headers**: Replaced narrative and sentence titles across historical entries with factual noun phrases aligned with `changelog_format.md` v1.2.0.
- **Added Lead-In Summaries**: Added 1–2 sentence `### Summary` blocks under every historical entry heading to provide immediate orientation.
- **Synchronized Table of Contents**: Fully rebuilt and verified all TOC navigation anchors.

## [1.2.2-dev2] - 2026-08-26 - Documentation: README Repairs Classification Architecture

### Summary

The Repairs section opened by explaining the boundary between Repairs and Integration Health rather than saying what the two Repairs are, and told readers to automate on a Repair, which is not something Home Assistant supports.

### Changed

- **The summary above the fold now names the two conditions and nothing else**: credentials refused, and the router not responding. It previously opened with the rule Home Assistant applies to its Repairs panel and a paragraph on what does not qualify — an explanation of a boundary, given to a reader who had not yet been told what was on either side of it.

- **"Automate on those the same way you would on a Repair" is removed.** You do not automate on a Repair: it is a card in a panel, with no entity and no state. The sentence was trying to say the non-Repair conditions are still actionable, and said something false to get there.

- **What does and does not earn a Repair moved into the fold**, as prose rather than a callout: the two-part test, then where each non-Repair condition reports instead — `drift`, `degraded_capabilities`, and the **SMS Storage Full** entity.

- **The Integration Health relationship is stated once and linked, not repeated.** A Repair also turns that sensor on, which is the practical point for someone writing an automation; what the sensor does is described in `README.md`'s **Self-Diagnosis** section and is not restated here.

### Notes

- **`zte_router_5g` carried the same wording and received the same rewrite**, recorded there as `[3.3.4-dev19]`. The two sections now read identically apart from the entity names.

---

## [1.2.2-dev1] - 2026-08-26 - Documentation: Repairs Platform Scope and Frequency Selector Correction

### Summary

Documented the distinction between Home Assistant Repairs and Integration Health diagnostic alerts, and corrected unit selector root cause explanations across project documentation.

Documentation only. No code, no tests, no entity changes.

### Changed

- **`README.md` § Repairs now says why a condition is or is not a Repair.** The section listed which two conditions raise one and named where everything else is reported, but never said that this is Home Assistant's rule rather than a choice this integration made — so a reader could reasonably conclude the rest was being ignored.
- **The identical rewrite was applied to `zte_router_5g`'s README** in the same pass, so the two do not diverge. That project's version carries an extra clause for `degraded_capabilities`, which is a surface it has and this one does not. Recorded there as `[3.3.4-dev13]`.

### Fixed

- **The `FREQUENCY` unit-selector root cause recorded in three documents here was wrong**, and is corrected in `AGENTS.md`, `docs/DEVELOPMENT.md` and two entries in this file. The selector is controlled by the `device_class`, not by `state_class` — verified against `homeassistant/components/sensor/websocket_api.py` in a running container: `sensor/device_class_convertible_units` supplies the selector's units and takes `device_class` as its only argument, `FREQUENCY` is in both `UNIT_CONVERTERS` and `DEVICE_CLASS_UNITS`, and `DEVICE_CLASS_STATE_CLASSES[FREQUENCY]` is `{MEASUREMENT}`.

  **The fix itself is unaffected** — the eight entities show the selector. What was wrong was the explanation, and it had begun propagating to the sibling projects through chore `C-012`, which is also corrected.

  `docs/DEVELOPMENT.md` additionally read "This is NOT fixed", which was stale.

---

## [1.2.1] - 2026-08-24 - Release: Connection Loss Repair Triggering, Signal Parsing Resilience, and Default Sensor Tuning

### Summary

- **Connection Loss Repairs**: The "router is not responding" Repair now triggers reliably across all failure modes, including refused connections when the router is powered off or relocated.
- **Signal Parsing Resilience**: Numeric signal parsing now filters out invalid non-finite readings before they reach entities or long-term statistics.
- **Default Sensor Tuning**: Instantaneous rate sensors now ship disabled by default on new installations to prevent clutter, leaving existing installations untouched.

### Changed

- **Disabled Rate Sensors on New Setups**: `current_download_rate` and `current_upload_rate` now ship disabled by default for new installations. Existing configured systems retain their current enabled state.

### Fixed

- **Connection Error Repair on Refused Connections**: The `conn_error` Repair ("Huawei router is not responding") now triggers on refused socket connections (e.g. router powered off, cable unplugged, or changed IP address) after the strike budget is spent, rather than only on timeouts.
- **Non-Finite Signal Value Rejection**: The signal parser now rejects `"inf"` and `"nan"` strings, returning `None` (unavailable/unknown state) to protect entities and long-term statistics database tables from invalid numeric data.

### Under the hood

- **Transport Seam & Coverage Enforcement**: Enforced 100% line and branch test coverage with a comprehensive HTTP-level simulated transport seam, write-refusal verification across all actions, and expanded repair contract sweeps.

## [1.2.1-dev17] - 2026-08-24 - Test Suite: Polling Deadline Seam-Test Concurrency Fix

### Summary

Addressed an intermittent timing failure in transport-seam repair tests by scoping the shortened timeout strictly after the initial baseline setup poll.

Test-only. No product code changed, and none was at fault.

### Fixed

- **`test_the_conn_error_repair_is_raised_only_once_the_budget_is_spent` failed intermittently with `assert 10 == (10 - 1)`.** The `short_fetch_timeout` fixture patched `FETCH_TIMEOUT` to 0.1 s for the whole test, including the clean setup poll that runs **before** the fault is armed. That poll makes 27 requests and takes 55-65 ms on an idle machine — roughly 40 ms of headroom. A loaded machine or coverage instrumentation spends it, the setup poll times out, `consecutive_failures` starts at 1 instead of 0, and nine armed polls total ten.
- **The strike budget was never wrong.** The assertion reported a `REPAIR_CONN_STRIKE_LIMIT` defect that did not exist, which is why the failure read as a product problem rather than a test one.
- **The shortened deadline now starts after the setup poll**, set inline through `monkeypatch` rather than by a fixture that covers the whole test. The clean poll runs against the real deadline, which is what it always needed.
- **The now-unused `short_fetch_timeout` fixture was removed.** It had exactly one caller.

### Notes

- **The fix already existed one test away.** `test_a_recovered_router_clears_the_repair_in_the_same_cycle` patches `FETCH_TIMEOUT` inline after its own clean poll and carries a comment naming this precise cause — "under coverage instrumentation a healthy poll can take longer than a tenth of a second". The same reasoning was never carried back to the test above it. Both now use one pattern.
- **Reproduced deterministically before being fixed**, rather than inferred from a rare failure. Running the test with eight busy CPU loops on a two-core container produced `consecutive_failures == 1` after the setup poll and `10` at the assertion on **six runs out of six**. An earlier attempt to reproduce it by shrinking the deadline alone did not, which is why the load reproduction was worth doing.
- **Verified against the same load.** Six runs after the fix, all pass. Full project command: 920 passed, 100% line and branch coverage. `ruff format` and `ruff check` clean.
- **The measured headroom is recorded in the test itself**, with the reproduction method, so the next reader does not re-derive it from a one-line assertion failure.
- **Why it surfaced now.** Nothing changed in this test or in the coordinator. It is timing-sensitive and always was; a slower run is all it takes. A run of the full suite at 143 s hit it where one at 104 s did not.

## [1.2.1-dev16] - 2026-08-24 - Device Tracker Architecture: Client Device Modeling via via_device_id

### Summary

Aligned tracker entity architecture with Home Assistant core recommendations for client devices parented via `via_device_id`.

Documentation only. No source code changes. Aligns the tracker naming architecture and implementation task with Home Assistant Core router standards (Developer Blog 2026/07/21 and Architecture Discussion #1414).

### Changed

- **`info/sub_devices_and_trackers.md` updated with the target HA architecture.**
  - **Architectural Distinction**: Explains the architectural distinction between logical sub-devices (internal slices of the router, e.g. Signal/Data/SMS/WiFi) and external network clients (independent hardware connected via the router).
  - **Target Design**: Documents the target design: modeling each client as an independent device linked to the router via `via_device_id`, setting `_attr_has_entity_name = True` with `name = None`.
  - **Design Justification**: Details the **Why** (clean `device_tracker.<hostname>` naming, parity with UniFi/FRITZ!Box, `dev_standards.md` §12 compliance), the **How** (`DeviceInfo` construction), and the **Consequences** (non-breaking entity registry behavior for existing users, UI presentation, multi-router disambiguation).
  - **Historical Context**: Preserves the full back-story and historical investigation notes.
- **`tasks/device_tracker_naming.md` refocused into an actionable implementation task.**
  - **Task Retitle**: Retitled: *Migrate Tracked Clients to Independent Devices via `via_device_id`*.
  - **Implementation Plan**: Structured into a concrete 4-step implementation plan (coordinator router device ID exposure, tracker `DeviceInfo` update, primary entity naming properties, and "Clients" sub-device cleanup).
  - **Test Requirements**: Includes automated test requirements (`tests/test_device_tracker.py` and `tests/test_mutation_gaps.py`) and live verification checklists.
  - **Workflow Conformance**: Conforms strictly to the issue tracking workflow format in `issue_tracking_workflow.md`.
- **`tasks/README.md` index updated** to reflect the new summary and verification date for `device_tracker_naming.md`.

---

## [1.2.1-dev15] - 2026-08-24 - Sensor Configuration: Write-Refusal Verification and Rate Sensor Defaults

### Summary

Added write-refusal property test suite and set instantaneous download/upload rate sensors disabled by default on new setups.

Closes cross-project chore `C-026` and two local tasks. One behavior change, visible on new installs only.

### Added

- **`tests/test_write_refusal.py` — the write-refusal property, pinned.** `C-026`: a method either does the thing or raises, never a success-shaped result having done nothing. The property already held in source; the assertion is what was missing.
  - **Behavioral Write Sweep**: A behavioral sweep over all nine writes, driven through the `endpoint_error` fault in `tests/transport.py` so the refusal is served by the fake router rather than patched in.
  - **AST Return Check**: An AST check that every write is annotated `-> None` **and** returns no value under it — the half a behavioral test cannot reach, since a method annotated `-> bool` invites a caller to branch on it.
  - **Registry Guard**: A registry guard, so a write added later cannot skip the sweep.
  - **Only the refusal half of ZTE's `test_dead_session_sweep.py` was ported, deliberately.** That sweep exists because the ZTE router answers `200 OK` with every value blank on a dead session, so a call reads it as "no data" and reports success. `huawei-lte-api` maps an error body onto an exception, so this project has no such failure mode and is owed no dead-session sweep.
  - **`endpoint_error` is `100002`, and the choice is load-bearing.** `_execute_with_retry` treats `125002`, `125003` and `100003` as session expiry and re-logs in, so a refusal served with any of those exercises the retry rather than the refusal.
  - **Three carve-outs named and held closed:** `logout` swallows by design during teardown, `_write_deadline` expiry does not raise because the command was sent and may have applied, and `set_net_mode` treats `-1` as unverified pending a read-back. A fourth now has to be argued for rather than added.
- **`_DISABLED_BY_DECISION` in `tests/test_entity_hygiene.py`**, with three tests, plus an `ALLOWED_SUPPRESSIONS` entry for the new file's `BLE001`. A default held in one keyword argument is one edit away from being reversed with nothing failing; this register makes that fail.

### Changed

- **`current_download_rate` and `current_upload_rate` now ship disabled by default.** Both are instantaneous samples taken once per poll — at the default interval, a reading every three minutes that nobody can act on, and a transfer that starts and finishes between two polls does not appear at all.
  - **No installed system is affected.** Home Assistant consults `entity_registry_enabled_default` only when it creates a registry entry, so an entity already registered keeps its state. New installs get them off; existing installs are untouched. The task that raised this had recorded the opposite, and the correction is in its closure stamp.
  - **Out of scope:** `max_download_rate` and `max_upload_rate` are session maxima rather than instantaneous samples, so the argument does not reach them. They were already disabled, for a different reason.
  - **Sibling Sensor Parity**: No sibling exposes an equivalent sensor — `sensor.py` in all three was searched — so this stayed a local decision rather than becoming a cross-project item.
- **`docs/all_sensors.md`, `docs/about_attribute_list.md` and the manifest baseline regenerated** by `.workbench/check_sensor_manifest.py --sync-docs`, which then reports in sync.
- **`README.md` in two places.** The Data group's disabled count from 6 to 8, and the Long Term Statistics tip, which told a user to add a `state_class` override to Download Rate without saying the entity must be enabled first for the override to do anything.

### Notes

- **`tasks/sms_sensor_categories.md` closed as already done, and its premise was false.** It claimed all seventeen SMS sensors carried no `entity_category`. Fourteen are `DIAGNOSTIC`, plus `sms_storage_full` in `binary_sensor.py`, and have been since before the task was raised. Three sit in the main list: `sms_unread`, `sms_total_msg`, `last_sms`.
- **The reason every SMS sensor ships enabled is now recorded**, in that task's closure stamp: parity with the Home Assistant core `huawei_lte` integration, so a user running both sees the same entities. It had never been written down, and was the only thing the task turned out to be missing.
- **No existing test needed changing for the rate-sensor default.** Nothing asserted the enabled state — `test_recorder_runtime.py` forces every entity on, and `test_sensor.py` covers units and value extraction.
- **Verification — full suite run in the devcontainer.** 920 passed, **100% coverage** with `--cov-branch` (the `fail_under = 100` gate holds), Test Depth PASSED, Assertion Audit PASSED, sensor manifest in sync, `ruff check` and `ruff format` clean.
- **The refusal sweep was mutation-checked rather than trusted.** Making `send_sms` swallow its refusal turned `test_a_refused_write_raises[send_sms]` red; making `reboot` swallow turned `[reboot]` red. `api.py` was restored from a backup and verified byte-identical by checksum both times. A sweep that has never been seen to fail is not evidence.
- **It is also not passing vacuously.** A probe confirmed the fault is genuinely served (`faults_served=1`), the login exchange still succeeds, and each write raises `ResponseErrorNotSupportedException: 100002` — the router declining the command, not a connection that never opened.
- **Two findings from the suite, both fixed.** The `# noqa: BLE001` in the new file needed an `ALLOWED_SUPPRESSIONS` entry, since the suppression sweep covers tests as well as source. And `test_a_refused_write_raises` originally used `pytest.fail` with no `assert`, which the Assertion Audit correctly flagged as a test that cannot fail; it was restructured to assert, rather than allow-listed.

## [1.2.1-dev14] - 2026-08-24 - Documentation: Sub-Device and Tracker Architecture Reconciliation

### Summary

Reconciled notes on tracker entity IDs, sub-device mappings, and standards alignment across repository documentation.

Documentation only. No code change. `.notes/info/sub_devices_and_trackers.md` was flagged stale in `dev13` on one point; reconciling it against source, the entity registry and `dev_standards.md` found six.

### Fixed

- **"The Implemented Pattern" described the reverted attempt.** It showed `_attr_has_entity_name = False` with the router title prepended in `name`, and claimed the resulting ID was `device_tracker.huawei_5g_example_hub`. None of that is the current code. Replaced with the real `name` property, the real entity IDs from the registry, and the reverted attempt recorded separately as history.
- **"Why Device Trackers Omit the Sub-Device Name" described something that does not happen.** Trackers carry `huawei_5g_clients_` today. Retitled to present it as the argument that was made, which is what it is.
- **All three rows of the "Where This Is Documented" table were wrong.** It cited `.notes/sub_devices_and_trackers.md`, which moved to `info/` on 2026-08-23; `.notes/dev_standards.md` §13 for tracker naming, but that file is at `shared/SharedNotes/dev_std/` and its §13 is Poll Control, with no section covering tracker naming anywhere; and the `device_tracker.py` class docstring for inline `has_entity_name` rationale, which does not exist — the docstring is one line.
- **"Warning for Future Changes" said the integration was unreleased** and that the breaking-change concern therefore did not apply. It shipped as `[1.2.0]` on 2026-08-20 and `manifest.json` reads `1.2.1`, so it does apply.
- **The claim that HA's own integrations use the short form is marked unverified.** It was carried as supporting fact; nothing had checked it against HA core, and it is question 1 of the open task.

### Added

- **A standards tension not previously recorded.** `dev_standards.md` §12 requires `_attr_has_entity_name = True` on every entity base class and writes no device-tracker exemption. `device_tracker.py` does not set it, so the current code already departs from §12 and the short form would depart further. Noted in both the reference file and §7 of `tasks/device_tracker_naming.md`.
- **Multi-router disambiguation reworked into its own section.** The previous text asserted the reverted scheme preserved it. The current scheme does preserve it, by a different route, and the short form would trade it for an HA-assigned `_2` suffix — recorded as a live part of question 1 rather than a settled downside.
- **Evidence for every retained claim.** The sensor rationale now cites the six platform line numbers, `SUB_DEVICE_LABELS` at `helpers.py:286`, and three registry rows confirming `has_entity_name: true`.

## [1.2.1-dev13] - 2026-08-24 - Work Queue: Device Tracker Naming Task Consolidation

### Summary

Merged duplicate task descriptions regarding tracker naming and documented unresolved questions.

### Changed

- **`tracker_entity_id_problem.md` merged into `tasks/device_tracker_naming.md`**, retitled *Create short device tracker names*. The merged file carries the back-story, the reverted attempt and its research, then states the two questions that are actually open: whether the long-form entity ID conflicts with Home Assistant guidance, and how a short form would be done if wanted. The second is recorded as having reference value either way.
- **The old file moved to `tasks/closed/`** with a stamp saying it was superseded rather than resolved, its status corrected from `OPEN`, and its relative links re-based for the deeper folder.

### Fixed

- **The two files contradicted each other on the current state.** `device_tracker_naming.md` asserted the entity ID as `device_tracker.huawei_5g_clients_<name>`; `tracker_entity_id_problem.md` said the post-revert state was undetermined. Settled against source and the registry.
- **`device_tracker.py` is the only one of the seven platforms not setting `_attr_has_entity_name`.** The other six set it `True`. With no entity description either, `Entity.has_entity_name` falls through to `False` — checked against the resolution order in the `homeassistant` package on the host, 2026.5.0b2.
- **Both recorded hypotheses are refuted.** All three tracker rows in `.devcontainer/.devconfig/.storage/core.entity_registry` store `has_entity_name: false` with a bare `original_name`, against a long-form `entity_id`. Hypothesis A blamed a stale stored `True`; there is none. Hypothesis B blamed an update path that never rewrote the flag; it evidently did.
- **The first of the two reverted changes was a no-op.** Adding `_attr_has_entity_name = False` set it to what it already resolved to. Only the `name` change had an effect, which is what produced the doubled ID.
- **`info/sub_devices_and_trackers.md` flagged as stale**, in both that file's header and the merged task. Its "as implemented" section describes the reverted attempt as current.

### Notes

- **Two candidates remain and the files cannot separate them:** the IDs are historical and HA has simply never regenerated them, or `ScannerEntity` with `device_info` set takes the device prefix regardless of `has_entity_name`. The deciding experiment — delete the registry rows, reload, read the IDs without Recreate Entity IDs — is recorded in §4 of the merged file and is not worth running until the first question is answered.
- **Open Task Count**: Task count is unchanged at five open, since two became one and none closed.

## [1.2.1-dev12] - 2026-08-24 - Code Quality: US English Spelling Standardization

### Summary

Applied US English spelling sweep across internal comments and docstrings in adherence with project style guidelines.

Comments and docstrings only. No executable code, no user-facing string and no identifier changed. Closes cross-project chore `C-028`, which asked for existing component text to be brought in line with `doc_style.md` §2 (US spelling), v1.1.0.

### Changed

- **Eleven British spellings corrected across five modules.** `cancelled` / `Cancelling` at `api.py:112`, `:115` and `const.py:44`, `:63`, `:65`; `behaviour` at `api.py:705` and `select.py:175`; `behavioural` at `helpers.py:300`; `memoised` at `sensor.py:237`, `:316` and `:2502`.
- **`canceled` was already this project's spelling**, which is why the five `cancel` corrections are alignment rather than a preference. `number.py:163`, `DEVELOPMENT.md:20` and two `changelog_local.md` entries all used the single-`l` form; `api.py` and `const.py` were the inconsistency. `asyncio.CancelledError` is an identifier and is untouched.

### Notes

- **User-facing text was already clean.** `strings.json`, `translations/`, `services.yaml`, `icons.json` and every `about` note were searched and returned no hits, so nothing a user reads changes.
- **`optimistic` is correct US English** and was deliberately left at `api.py:651`, `helpers.py:548`, `switch.py:237` and `:267`. A naive `optimis` pattern flags it; it is not a UK spelling.
- **The wordlist used was wider than `doc_style.md` §2's table**, which lists nine pairs. The sweep also covered `-ise`/`-ize` verbs, `memoise`, `cancel`, `favour`, `labour`, `honour`, `whilst`, `amongst`, `labelled`, `modelled`, `fulfil`, `licence`, `metre`, `catalogue` and `dialogue`. `custom_components/` re-scans clean against that list.
- **`docs/` and `README.md` are outside this chore's scope**, which names component text, and were not swept. They are not clean: a scan on the same wordlist returns hits including `honour`, `favour`, `licence`, `initialis`, `grey`, `colour`, `centre`, `customis`, `summaris`, `recognis` and `modelled`. Recorded here rather than fixed silently, so the scope question is visible if a documentation sweep is raised later.
- **Verification was a source re-scan and an `ast.parse` of each edited module.** The test suite was not run; no executable line changed, and every replacement is the same length or shorter, so no line-length limit can have been crossed.

## [1.2.1-dev11] - 2026-08-24 - Work Queue: Root Task Reconciliation and Todo Cleanup

### Summary

Reconciled root work queue notes, archived superseded tasks, and converted remaining items into concrete tasks.

Documentation only. A second sweep over the `.notes/` folders the first migration run never enumerated. Every folder here is prompt-owned except `errors/`, which is empty — so the sweep came down to the root `todo.md`, which was not.

### Changed

- **`todo.md` reconciled and now empty of open items.** Seven entries were carried as open. One had shipped — the Delete All SMS **action** exists at `__init__.py:177`. One had been declined and recorded as such in `docs/ROADMAP.md`. Four duplicated roadmap entries and were ticked with a pointer to the entry that owns each. **A ticked box means gone from the list** — delivered, declined, or owned somewhere that is actually read.
- **Two became tasks**, because neither is a roadmap feature and neither had anywhere else to live:
  - **Rate Sensors Task**: `tasks/rate_sensors_default.md` — `current_download_rate` and `current_upload_rate` ship enabled and carry no `entity_registry_enabled_default`. Whether they should is undecided, and disabling them on an installed system is user-visible.
  - **Delete All SMS Task**: `tasks/delete_all_sms_button.md` — the action is delivered; the open question is whether to add a button as well, for an operation that is irreversible and has no undo on the router side.
- **One half-item is recorded as carried nowhere:** the "non logged in mode" part of the config-flow entry. The roadmap covers opting out of client tracking; it does not mention that.
- **`.notes/proj_structure.md` corrected** — `tasks/` added, and `issues/` re-described as the ad-hoc bucket rather than the bug tracker.

## [1.2.1-dev10] - 2026-08-23 - Work Queue: Tasks Folder Restructuring and Issue Migration

### Summary

Migrated historical issue records into structured task directories and verified queue compliance.

Documentation only. `tasks_folder_migrate` run against this project — the first project to adopt the per-project work queue, and the template the other three copy.

### Changed

- **Fourteen entries classified out of `.notes/issues/`:** 2 to `tasks/`, 6 to `tasks/closed/`, 5 to `info/`, and 3 left where they are because a shared prompt writes to their folders (`issues/masked_errors/` and `issues/testing_deeper/`). Every moved file carries a note at the top saying where it came from, where it went and why. `check_queue_format.py --project ha-huawei-router-5g-monitor` reports `PASSED`.
- **One task is open:** `tracker_entity_id_problem.md`, where the attempted change was reverted and the proper fix is written up but not done.
- **`login_lockup_202608/` closed on the same pass.** Its only outstanding item was the restructured `set_net_mode` read-back, which `[1.2.0-dev56]` recorded as still unverified on hardware. The attended run of 2026-08-20 had already exercised it — `hardware_check_20260820_180931.md`, 25 passed and 0 failed, with four rows covering it: the `net_mode.NetworkMode` read-back, `set_net_mode` itself (before `00`, target `03`, after `03`), the confirmation path accepting outright rather than answering `-1`, and the restore. The task was open for the length of one report read.

### Closed by verification rather than by record

Four documents were archived on evidence read from the source, not on anything the documents said:

- **`ha_entity_naming_plan.md`** — implemented past its own recommendation. It proposed Option B and called Option C overkill; Option C shipped. No `name=` fields remain in `sensor.py`, `switch.py` or `binary_sensor.py`, and `translation_key` is set on 124 sensors, 24 binary sensors and the `network_mode` select.
- **`uptime_timestamp_strategy_20260523.md`** — **its own status line was wrong.** It says the Huawei coordinator was not yet updated; `uptime_timestamp` is at `sensor.py:419` and the reboot-margin latch at `coordinator.py:717`, `:744` and `:770`. The stamp records the correction rather than overwriting the claim.
- **`sub_device_review.md`** — its one Moderate recommendation, removing `preferred_network_mode` as redundant with the `network_mode` select, was rejected, and the reasoning is in the code: `sensor.py:691` records that the control writes the value and the sensor reads it back, so a disagreement means the router refused or altered the request.
- **`best_connection_options.md`** — superseded by `docs/best_connection_logic.md`, which replaced the "is 5G NR active?" stub the options paper was written against.

`new_device_alert_options.md` went to `info/` rather than `tasks/`: the feature is a `docs/ROADMAP.md` entry, and a roadmap item is not a task.

### Second pass — `info/`

`issues/` is where tasks were expected to be; `info/` turned out to hold three task-shaped documents, so the migration prompt now runs over both folders in that order.

- **`info/updates_202608/` moved to `tasks/closed/`** — the August scoping prompt and its 182 KB execution record, titled "Huawei outstanding work". It delivered the `[1.2.0]` release of 2026-08-20. Verified against this changelog: every plan-step row carries a commit hash or dev tag, and 34 of the 35 tags it cites resolve to entries here; the 35th is a `unifi_network_monitor` tag in a cross-project comparison. Its §H baseline — 11 partial branches, 4 zero-assertion tests, 4 ruff errors — was closed the same day it was taken.
- **Both items it listed as open were already discharged**, and neither had been written back. The attended `set_net_mode` read-back passed on 2026-08-20 (`hardware_check_20260820_180931.md`, four rows). The `FREQUENCY` unit-selector item was fixed, and `[1.2.0-dev32]` records `AGENTS.md` as still carrying the claim two days later.
- **`info/huawei_data_elements/history/2026-08_extra_fields/extra_fields_decide_202608.md` stays in `info/`.** Its entity set shipped at `[1.2.0-dev11]`; its endpoint half is superseded by `docs/huawei_how_to_access.md`, and its entity-level decisions — sub-device, category, `enabled_default`, entity ID, display name — are recorded nowhere else. Two pointers describing the build as the next step were corrected to past tense.

## [1.2.1-dev9] - 2026-08-23 - Documentation: Repairs Table Correction and Exception Logging Pitfalls

### Summary

Corrected Repairs documentation table and added development notes regarding transport exceptions and numeric parsing pitfalls.

Documentation only. No source or test change.

### Fixed

- **The README's Repairs table described `zte_router_5g`.** It was a verbatim copy with the brand swapped, and it had been wrong since it was written: it listed **"data has changed unexpectedly"** and **"SMS storage is full"**, neither of which is a repair on this project, and it **omitted `auth_failed`** — the one repair a user can act on, since it opens the reauthentication dialog. `strings.json` declares two issue keys and always has.
- **Both removed rows now say where the condition actually surfaces**, so the correction does not read as those conditions no longer being detected: a firmware field change is Integration Health `severity: warning` with the detail in the `drift` attribute, and a full message store is the **SMS Storage Full** binary sensor.
- **Connection Error Row**: The `conn_error` row's "10 consecutive failed fetches" was true only for timeouts until `[1.2.1-dev7]`. It is now true for every failure type, so the row stands unchanged and is accurate for the first time.

### Added — `docs/DEVELOPMENT.md`

- **The repair and the fault probe belong to the failure count, not to one exception type**, recording why both moved out of the `TimeoutError` branch, the `zte_router_5g` parity, and that the change is user-visible.
- **Non-finite values are not numbers**, filed beside the two existing `parse_signal_value` pitfalls, including that the `try`/`except` in `_parse_complex_int` became unreachable and was deleted rather than left behind a pragma.

### Notes

- **The divergence the copy exposed is now a cross-project item**: `x_project/repair_set_alignment.md`. All four projects detect the same conditions and surface them four different ways, with three different keys for "cannot reach the device". One decision comes first — which conditions warrant a card — and no per-project work should start before it.
- **Not linted, at the owner's instruction.** `prettier` has not been run over `README.md` or `docs/DEVELOPMENT.md`.

## [1.2.1-dev8] - 2026-08-23 - Test Suite: Centralized Sensor Manifest Verification Migration

### Summary

Removed duplicate about-note doc drift test in favor of the centralized sensor manifest checker.

No source change. Completes R7 of the `about_list_generator` spec, and with it chore `C-013` and that spec's last open cell.

### Removed

- **`test_about_attribute_list_doc_matches_the_code`, and its `_documented_about_notes` helper.** `check_sensor_manifest.py --check` regenerates `docs/about_attribute_list.md` from the code and fails on any difference, which covers everything the test asserted — an entity missing from the document, an entity in the document that no longer exists, and a note reworded on one side only. The spec's R7 says to replace the test with that check and **not to keep both**; Huawei was the only project in the family that ever had it.
- **The cost of keeping it was a second parser.** The test read the shipped document with a regex of its own, so the generator's table format had two consumers and one owner. `--sync-docs` already flattens single-group projects, partitions entities that have no note into their own table, and leaves final presentation to prettier — any of which would have broken that regex and surfaced as a red suite pointing at the parser rather than at a problem.
- **Doc Resolver Helper**: `_shipped_doc` stays: `test_value_min_max_doc_matches_the_code` still uses it, and that document has no generator-side equivalent.

### Notes

- **Test Count & Coverage**: Test count 904 → **903**, coverage unchanged at 100% line and branch. `Sensor: Check Manifest` reports in sync across 160 entities, which is now the only guard on that document and runs inside `Validate All`.
- **Agent Guidance**: `AGENTS.md`'s "Tests that will stop you" table lists the task in the removed test's place, flagged as a task rather than a pytest test so the distinction is not lost.

## [1.2.1-dev7] - 2026-08-23 - Connection Resilience: Refused Connection Repair and Non-Finite Signal Value Rejection

### Summary

Extended connection error repair triggers to handle refused socket connections and hardened signal parser against non-finite float strings.

Two defects found by the transport-seam work of `[1.2.1-dev6]` and recorded there rather than fixed. Both are source changes, with each test verified to fail against the pre-fix code.

### Fixed

- **The "router is not responding" repair could not be raised by the most ordinary failure there is.** `conn_error` and the fault probe both sat on the `TimeoutError` branch, while a router that is powered off, unplugged or moved to a new address answers with a **refused connection** — which arrives as `HuaweiConnectionError` and took the general branch instead. That path could fail every poll indefinitely and never raise the card whose own text asks the user to check that the router is powered on and reachable. Both are now reached from either branch through `_async_report_unreachable()`, keyed on the failure count alone, which is how `zte_router_5g` has always done it. The strike limit is unchanged, so the card still waits out `REPAIR_CONN_STRIKE_LIMIT` consecutive failures — about half an hour at the default interval.
- **The fault probe now runs for a refused connection too**, which is the case it is most useful in: it opens a fresh connection to separate "the router is down" from "our pooled session is wedged", and that distinction took an hour to establish by hand during the 2026-08-17 lockup.
- **`"inf"` and `"nan"` reached entities as numbers.** `float()` accepts both, so `parse_signal_value` returned them unchanged: `_safe_int` then raised `OverflowError` or `ValueError` from inside a `value_fn` nothing catches, and `_safe_float` would have published infinity as a sensor state and carried it into long-term statistics, where it cannot be taken back. Non-finite results are now rejected at the parser — the single point every numeric value in the component passes through — and return `None`, so the entity goes *unknown*, which is what an unreadable value is. Not observed from a router; found while replacing a test that had patched the parser to reach the branch.

### Changed

- **`_parse_complex_int` no longer wraps `int()` in a `try`.** The guard existed only for the non-finite case, which is now impossible: `parse_signal_value` returns a finite float or `None`. Removed rather than left as unreachable code behind a coverage pragma.

### Notes

- **Test Count & Mutations**: Test count 895 → **903**, 100% line and branch, zero partial branches, assertion audit 0 of 747, depth PASSED. **Two mutations verified**, each restored by file copy and confirmed by checksum: removing the finite check failed nine tests, and reverting the general branch to skip `_async_report_unreachable` failed the refused-connection test alone.
- **Behavioral Test Renaming**: `test_a_router_that_refuses_the_connection_raises_no_repair` recorded the old behavior as an assertion so that changing it would have to be deliberate. It is now `..._raises_the_repair`, asserting absence at nine consecutive failures and presence at ten.
- **`tests/test_reliability_ext.py` needed an awaitable probe.** Its API stub was a bare `MagicMock`, which was sufficient while the general branch never awaited anything; it does now.
- **User-visible, and it needs a `CHANGELOG.md` line when 1.2.1 is cut**: a Repairs card now appears after sustained failure in cases where none appeared before.

## [1.2.1-dev6] - 2026-08-23 - Test Infrastructure: Transport Seam, Depth Checks, and Repair Contracts

### Summary

Added simulated transport router seam with requests_mock, closed depth check findings, and expanded repair contract sweeps.

No shipped code changed. Tests, test tooling and documentation. Closes chores **C-021**, **C-022** and **C-023**; `Tests: Depth Check` now reports **PASSED** here.

### Added — the fake router

- **`tests/transport.py`** — a router at the HTTP transport, so a test drives a real poll instead of replacing the API object. `dev_standards` §11 (1.32.0) asks for the transport to be faked rather than the project's own boundary; the three sibling projects do that with `aioclient_mock`, which intercepts `async_get_clientsession` and so reaches nothing here. This project talks through `huawei-lte-api`, which holds its own `requests.Session`, and the equivalent is **`requests_mock`** — shipped by `pytest-homeassistant-custom-component` exactly as `aioclient_mock` is, so **no dependency was added**.
- **A payload becomes a wire body in one expression.** The library parses with `xmltodict.parse` and unwraps `data["response"]`, so `xmltodict.unparse({"response": payload})` is its exact inverse and no XML is written by hand. The map covers all 26 endpoints a poll reaches; anything absent answers `100002: No support`, which is what a router that does not implement an endpoint sends.
- **Faults are served, never patched.** Six of them, and each is a payload or a transport error: `session_expired`, `csrf_expired`, `no_rights`, `unreachable`, `timeout`, `endpoint_error`, `endpoint_missing`. The library maps an `<error><code>` body onto its own exception types, so `api.py`'s classification of session expiry runs for real.

### Added — tests

- **`tests/test_transport_seam.py`**, eleven tests driving every declared outcome and every accumulation gate through a real poll. `FETCH_STRIKE_LIMIT`, `HEALTH_DRIFT_STRIKE_LIMIT` and `REPAIR_CONN_STRIKE_LIMIT` are now driven rather than asserted — the deepest test drives **13 consecutive polls**, against a previous best of two.
- **Three publish-moment captures**, one per file that stubs `async_write_ha_state`: the pause-polling switch, the mobile-data switch after a confirmed write, and the polling-interval number's optimistic publish. Each asserts what the entity read at the moment of the publish rather than what it held afterwards.
- **Six repair and severity contract sweeps** (chore C-022 step 8): every repair key has a title and description in both translation files; no orphan `issues.*` entry survives a rename; every repair the code raises is in the list `async_remove_entry` deletes; every published `severity` is one of the five §19 strings and never `None`; every finding is classified as drift or capability, never both; and two vacuity guards pinning the counts so a sweep cannot quietly shrink.
- **The config-flow seam is driven for real** — `_validate_credentials` now runs against the fake router in three tests, including one full user flow with nothing patched, asserting that the normalized MAC it derives becomes the entry's unique id. The remaining branch patches are allow-listed in `tests/test_depth_allowlist.txt` with the reason.

### Fixed — tests

- **A patched `parse_signal_value` replaced with a real input.** `test_parse_complex_int_error_branch` patched the function to return a string so that `int()` would raise, with a comment recording that no real input had been found. `"nan"` is one: `parse_signal_value` returns `float("nan")` and `int(nan)` raises `ValueError`. The mock sat exactly where the defect would be.
- **Test Count & Mutation Suite**: Test count 868 → **895**, 100% line and branch, zero partial branches, assertion audit 0 of 744. **Nine mutations verified**, each restored by file copy and confirmed by checksum: the repair gate constant, the fetch strike budget, the drift strike budget, the session-expiry code classification, a removed repair description, an orphan issue key, a shortened removal list, a `severity` forced to `None`, and a drift finding re-tagged as a capability.

### Changed — tooling

- **`check_test_depth.py` no longer under-counts a loop** (workbench source, all four projects). Its SEQ sweep multiplied a drive only by a literal `range(3)`, so `range(REPAIR_CONN_STRIKE_LIMIT)` — the better-written form — counted as one poll and the gate it drives was reported as never driven. It now resolves a gate constant and a `constant ± n` bound, and counts module-level test helpers as drives, which its REACH sweep already did. The change can only raise a count, so it cannot invent a finding.

### Notes

- **`conn_error` cannot be raised by a refused connection**, and the repair's own text asks the user to check the router is powered on and reachable. Both the repair and the fault probe sit on the `TimeoutError` branch; a router that is off or has moved address answers with a refused connection and takes the general branch instead. Recorded as an assertion in `test_a_router_that_refuses_the_connection_raises_no_repair` so that changing it is a deliberate act, and carried forward as an open question rather than fixed here.
- **`_parse_complex_int` raises `OverflowError` on `"inf"`.** Its contract is to return the raw string for anything it cannot turn into a number, and `float("inf")` parses while `int()` on it raises an exception the `except (ValueError, TypeError)` does not catch. Not seen from a router; recorded rather than changed.
- **A 125002 body proves nothing about this project.** `huawei-lte-api` catches `ResponseErrorLoginCsrfException` internally, reloads the session and retries once, so a test serving that code passes whatever `api.py` does with it. `session_expired` therefore serves **125003**, which the library does not retry. Found by a mutation that survived.
- **`requests_mock` lowercases `request.path`**, so `lan/HostInfo` arrives as `lan/hostinfo` and a case-sensitive fixture answers "no support" — indistinguishable from a router that does not implement the endpoint. Every comparison in `transport.py` is normalized.

## [1.2.1-dev5] - 2026-08-23 - Documentation: Access Methods and Development Guides Synchronized

### Summary

Synchronized access method documentation with development reference guide.

### Changed

- **Development Docs**: Brought `huawei_how_to_access.md` up-to-date and also updated `DEVELOPMENT.md` to minimize overlap with it.

## [1.2.1-dev4] - 2026-08-23 - CI & Tooling: Typing and Test Bumps, Obsidian Gitignore Rule

### Summary

Bumped typing and test dependencies, updated git ignore rules, and corrected changelog release date.

### Bumps

- **Validate Bump**: Bumped `mypy` from 2.3.0 to 2.3.1
- **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.356 to 0.13.357

### Changed

- **gitignore**: Updated `.gitignore`to add `.mdbase/` an Obsidian folder.
- **Changelog**: Updated `CHANGELOG.md`to correct last release date.

## [1.2.1-dev2] - 2026-08-22 - CI & Compatibility: Workflow Updates and Platform Support Matrix

### Summary

Bumped shared validation CI workflow and documented Home Assistant platform version compatibility.

### Bumps

- **Shared CI**: Bump `.github` Shared CI Validation via SHA from v2.0.12 to v2.0.14
- **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.355 to 0.13.356

### Changed

- **HA Compatibility**: Updated `ha_compatibility.md`to list the Home Assistant version/API compatibility of the project.
- **tasks.json**: Updated `tasks.json` with in-line comments to say edit source not the clone.

## [1.2.1-dev1] - 2026-08-20 - Tooling: Ruff Linter Version Bump

### Summary

Bumped Ruff linter dependency.

### Bumps

- **Validate Bump**: Update `ruff` from 0.16.2 to 0.16.3

## [1.2.0] - 2026-08-20 - Release: New Sensor Entities, Data Projections, Control Switches, and Health Monitoring

### Highlights

- **WiFi Switch**: Turn your main router WiFi on and off, plus Guest WiFi.
- **Reconnect Button**: Quick reconnect now available, in addition to existing full reboot.
- **Data Use Projection**: Predict and track monthly data usage for your billing cycle.
- **Longer SMS**: Send longer SMS messages (up to 612 characters), same as Router web GUI.

### Summary

- **Controls & Actions**: Adds a Master Wi-Fi switch, a Reconnect button, and a device tracker cleanup action.
- **38 New Entities & End-of-Cycle Forecast**: Adds broad diagnostic, system, and signal sensors across eight new router endpoints, including a Projected Usage forecast sensor.
- **Dynamic Network Mode Selection**: Dynamically discovers supported cellular network modes from the router (including 5G Only) while preventing accidental band resets.
- **Resilience & Health**: Introduces an Integration Health diagnostic sensor with 5-state severity and firmware API change detection, automated follow-up refreshes after reboots, and bounded write execution.
- **Connection Recovery & Timeouts**: Recovers automatically from transport timeouts by resetting wedged sessions, clearing stale sockets, and enforcing internal fetch deadlines to preserve partial poll data.
- **Entity Identity & Guidance**: Migrates device tracker unique IDs to entry-scoped identifiers, standardizes `about` attribute guidance notes across all entities, and upgrades the underlying client library to `huawei-lte-api` 2.0.1.

### Added

- **New Router & Signal Entities**: Added 38 entities across eight router endpoints, including identity sensors, System metrics, VoLTE and binary sensors, Signal diagnostics, and a **Router Diagnostics** connection status sensor.
- **Projected Data Usage**: Added a data usage forecast sensor that calculates projected monthly bandwidth consumption with credibility and confidence attributes.
- **Master Wi-Fi Switch**: Added a master Wi-Fi radio control switch that safely toggles the 2.4 GHz and 5 GHz hardware radios.
- **Reconnect Button**: Added a button to re-establish cellular data sessions on demand.
- **Entity Cleanup Action**: Added a `cleanup_unused_entities` action (with dry-run preview by default) to remove stale device tracker entities left behind by transient guest devices.
- **Integration Health Diagnostic Sensor**: Added a diagnostic problem sensor monitoring endpoint availability, standardized 5-state severity (`ok`, `degraded`, `warning`, `error`, `unknown`), and unexpected firmware-driven changes.
- **Action Icons & Context**: Added full icon translations for all registered actions across automation and script editors.

### Changed

- **Dynamic Network Mode Discovery**: The Preferred Network Mode select entity now queries the router for its exact supported modes (e.g. `Auto`, `5G Only`, `4G Only`) rather than offering static, unsupported presets.
- **Entity Details Guidance**: Reviewed and polished all 160 entity `about` attribute descriptions across Home Assistant entity dialogs to provide clear, standardized operational guidance and threshold interpretations.
- **Underlying Client Library**: Updated the underlying `huawei-lte-api` library to 2.0.1, ensuring compatibility with modern SCRAM authentication and future firmware releases.
- **Follow-Up Refresh Automation**: Pressing Reboot or Reconnect now automatically schedules an asynchronous follow-up poll when the router reconnects, including while background polling is paused.
- **Bounded Writes & Fetch Deadlines**: Write actions and concurrency locks are strictly bounded to prevent background stalls, and polling loops enforce internal deadlines to preserve collected endpoint data during slow responses.
- **HACS Minimum Version Requirement**: Enforced the minimum Home Assistant version requirement (2025.1.0) in HACS package metadata.

### Fixed

- **5G Network Mode Mapping & Band Safety**: Added full mapping for 5G-Only mode (`08`), handled transient radio re-registration responses, moved confirmation read-backs outside locks, and ensured mode changes preserve active cellular band selections.
- **Connection Recovery on Timeout**: Automatically resets and closes underlying HTTP sessions on coordinator timeouts, clearing stale sockets and rebuilding fresh client sessions without requiring a Home Assistant restart.
- **Device Tracker Multi-Router Conflicts**: Migrated device tracker unique IDs to be scoped per configuration entry, preventing entity collisions and missing client devices on setups with multiple Huawei routers.
- **Session Logout & Traffic Reset Calls**: Corrected library method bindings for session logout and traffic counter clearing, ensuring active sessions are properly closed on reload.
- **SMS Parsing Resilience**: Hardened inbox parsing to handle empty message indices without dropping remaining inbox items.
- **Repair Issue Titles**: Added vendor-prefixed translation strings for authentication failure and connection loss repairs in the Home Assistant Repairs dashboard.

## [1.2.0-dev77] - 2026-08-20 - Hardware Verification: Switch Matching and SIM Masking

### Summary

Fixed friendly-name switch matching in hardware verification scripts and masked SIM telephone numbers in console output.

Both findings come from the owner's attended hardware run on 2026-08-20. The run itself was clean — 25 passed, 3 declined — and every published-state row matched its device row. Neither fault is in the integration; both are in the script that checks it.

### Fixed

- **`set_guest_wifi published` skipped with "entity or Refresh button not found".** `_find_switch` matched `entity_id.endswith("_" + key)`, and **entity ids are built from the entity's name, not its description key**. `guest_wifi` is named "Guest Network", so the entity is `switch.huawei_5g_wifi_guest_network` and the match failed. It held for `wifi` and `mobile_data` by coincidence, which is why the flaw shipped. The check skipped honestly rather than passing wrongly, but the effect was that **the one switch on an open, unauthenticated network was the only one whose published state went unverified**.
- **Matched on friendly name instead**, which is what `_find_entity` already does for the select and the Refresh button. `exclude="guest"` handles the one real collision, since "wifi" appears in the guest switch's name too. Verified against the live instance: all three switches now resolve, including `switch.huawei_5g_wifi_guest_network`.
- **The SIM's own number is masked to its last four digits on the console.** The report has handled this correctly since the split — the full number goes to the gitignored detail file and `.reports` shows `[withheld]` — but the console printed it in full, twice: the "sending to" line and the confirmation prompt. A terminal transcript is pasted into a chat or an issue at least as readily as a report is. Four digits is enough to recognize your own SIM before confirming a charged send, which is the only reason it is shown; the detail report still records the full number.

### Notes

- **`unique_id` was the better key and was rejected on cost.** It is `f"{entry.unique_id}_{description.key}"`, so it maps exactly to what the calling code knows — but the entity registry is not on the REST API, and reaching for the websocket to resolve one entity is more machinery than this check earns. The reasoning is recorded at the function so the next person does not re-derive it.
- **The next attended run is the one that matters.** `set_guest_wifi published` should appear as a real row rather than a skip. Until it does, that switch has never had its published state verified on hardware.
- **Suite Status**: Suite **868 passing**, ruff clean, CLI parses. No integration code changed.

## [1.2.0-dev73] - 2026-08-19 - Actions: Encoding-Aware SMS Length Limits

### Summary

Implemented encoding-aware length limits for SMS messages supporting up to 612 GSM-7 characters and 268 UCS-2 characters.

Raised by comparing the router's own interface against `zte_router_5g`. The expectation was that Huawei's ceilings were slightly tighter; the finding was that the integration's ceiling had nothing to do with the router at all.

### Fixed

- **`send_sms` rejected any message over 160 characters.** The service schema carried a flat `vol.Length(min=1, max=160)` — a bare literal with no constant and no comment. 160 is the single-segment GSM-7 figure. This router's interface advertises **612 ASCII and 268 UCS2**, so the integration refused messages the hardware would have sent, at roughly a quarter of the available length.
- **The limit now follows the encoding.** A message drawn entirely from the GSM 03.38 alphabet is packed as septets; one emoji or curly quote forces UCS-2 for the whole message and more than halves what fits. A flat limit is wrong in both directions — too small for plain text, and silent about the halving. `_validate_sms_length()` picks the ceiling from the content and raises `ServiceValidationError` naming the length, the limit, the encoding and the segment count.

### Added

- **`SMS_SEGMENTS_MAX = 4`, `SMS_MAX_CHARS_GSM7 = 612`, `SMS_MAX_CHARS_UNICODE = 268`**, with the arithmetic recorded: both figures divide exactly by one segment (4 × 153, 4 × 67), which is what confirms they are concatenation boundaries rather than arbitrary numbers. `zte_router_5g` allows five segments, and that is the only reason its constants differ.
- **`is_gsm7()` and `GSM7_CHARS` in `helpers.py`**, ported from `zte_router_5g`, which established the alphabet table.
- **`sms_too_long`** in `strings.json` and `translations/en.json`.

### Notes

- **The check cannot live in the schema.** `vol.Schema` validates a value in isolation and cannot ask which alphabet is in play. The schema keeps the GSM-7 figure as a coarse outer bound and the real check runs in the service handler, before anything reaches the router.
- **The tests were proven to fail against the flat limit** before being kept — three of five cases. The pair that matters is the same character count passing as GSM-7 and being refused as Unicode, which is the distinction a single number cannot express.
- **`README.md` needed no change.** Its length table already stated 612 and 268 and said that going over is "rejected with an error naming the limit that applied" — which was **false** until now, since the flat cap rejected at 160 with a generic schema error. The document described the intended behavior; the code now delivers it.
- **The ceilings come from the router's web interface, not from the API.** `sms.config` is the block most likely to publish them and has not been probed; noted in `huawei_how_to_access.md` for whoever does. Behavior past four segments is untested — the integration refuses rather than finding out.
- **Suite Status**: Suite **868 passing**, coverage **100% line and branch**, ruff and mypy strict clean, assertion audit 0 of 720.

## [1.2.0-dev71] - 2026-08-19 - Logging: SMS Payload and Phone Number Privacy

### Summary

Redacted personal SMS message contents and sender phone numbers from debug and info log records.

Raised by an external review of the README's privacy claim, and the claim was the thing that was wrong.

### Fixed

- **The SMS payload was logged verbatim at `debug`.** `coordinator.py` logged `data["sms_list"]` whole, and that block carries `Phone` and `Content` for every message — so a debug log held the sender's number and the full text of every SMS. It now logs the **shape**: the message count and the field names, which is what the line existed for. `parse_sms_list` has to tolerate payload variance; keys and a count diagnose that, values never did. Same pattern as `api.set_guest_wifi`, which logs `payload keys` only.
- **The sender's number was logged at `info`.** That reaches every user's log on a default install with nothing enabled — the only personal datum that did. The line now reads `New SMS received`. Nothing is lost: the bus event still carries `phone` and `content`, which is where the README's own automation example reads them from.
- **`README.md` said neither of these happened.** It claimed debug logs "not response payloads" and that the text of SMS messages "are not written to it", directly above a warning that log files have no redaction and an instruction on how to export one. Rewritten to state what is now true, and the sender-number caveat is gone because the behavior is gone.

### Notes

- **The asymmetry is what made this worth fixing rather than documenting.** `diagnostics.py` pseudonymizes both fields — a capture reads `"Phone": "phone-1"` and `"Content": "<Content: 7 chars>"`. The log path had no redaction layer at all, and it is the one users are told to paste into an issue report.
- **The test now guards the property, not the string.** It asserted `"Raw SMS list" in caplog.text` — which passed *because* the dump existed. It supplies a message with a real-looking number and body, asserts the shape is present, and asserts both values are **absent**. A second test asserts the `info` line carries no number while the event still does.
- **Payload Logging Audit**: Only that one line dumped a payload; every other `_LOGGER` call logs status, endpoint names or error text. Checked across the component.
- **Shared Standards §20**: Shared: `dev_standards` **1.30.0** extends §20 from the diagnostics download to `_LOGGER` — never log a device payload verbatim, log its shape, and keep identifiers in the bus event rather than the line announcing it. The section's reasoning always applied; its scope had stopped at the surface that already had redaction.
- **Suite Status**: Suite **863 passing**, coverage **100% line and branch**, ruff and mypy strict clean.

## [1.2.0-dev70] - 2026-08-19 - Controls: Switch Write Latching and State Retention

### Summary

Added state latching to switch entities to prevent state flicker and preserve confirmed positions across polls.

Reported from live use: pressing **WiFi**, **Guest Network** or **Mobile Data** toggled, sprang back to the old position, and stayed wrong until a refresh. In both directions, on every press.

The write always worked. The router always changed. The confirmation always succeeded. **The switch published the pre-write value anyway.**

### Fixed

- **`is_on` now reads a latch, not the coordinator payload.** `confirm_write` verifies one key and **discards the block it read**, so after a confirmed write `coordinator.data` still holds the pre-write value. `async_write_ha_state()` then re-evaluated `is_on` against it and re-stamped the old position over the frontend's optimistic toggle. `_last_known` is updated on every coordinator update and set directly by a confirmed write, so the confirmed value is stored before it is published. It falls back to the payload only while unseeded, so a switch that has not yet seen a poll still reads correctly.
- **A poll that omits the key no longer disturbs the position.** Previously it returned `None` and the switch went `unknown`.

### Notes

- **This was a regression, and its cause is precise.** `[1.2.0-dev23]` implemented Section 22's read-back and removed `await self.coordinator.async_force_refresh()` from all three switch write paths. That refresh had been repopulating the payload — the thing that made the publish show the new value. Nothing replaced it. `select.py` kept its refresh and was never affected; `number.py` is options-backed and sets its own value directly. Both were checked.
- **Section 22 already required the latch** — "never render a missing key as an off/false position… latch the last reported position and hold it". This project had never implemented that bullet, which is why the same read-back works in `zte_router_5g` and failed here. The `dev_std_review` recorded §22 as `PARTIAL` for this project with exactly that reason; the value that reached the conformance matrix on 2026-08-17 was `DONE`.
- **The new tests were proven to fail against the pre-fix code** before being kept — six failures across the three switches. They are parametrized over every device-writing switch, so a fourth switch is covered by adding a row rather than a test, and they capture what `is_on` reads **at the moment of the publish**, with the payload deliberately left stale. Asserting afterwards would miss a publish that sent the old value.
- **`hardware_check.py` gained a published-state row per write**, additive rather than replacing the device read-back — the two answer different questions and the device one was never wrong. It forces a Refresh first, because entity state is only as fresh as the last poll and polling may be paused or on a long interval.
- **Shared Standards §22**: Shared: `dev_standards` **1.29.0** gives the latch bullet a `**Test:**` clause and its own coverage row, plus a hardware-script rule to verify what was published. Cross-project audit is chore **C-019** with `stubbed_publish_tests.md`; the static check that would ban stubbing the publish is **parked**, with reasons, in that file.
- **Suite Status**: Suite **861 passing**, coverage **100% line and branch**, ruff and mypy strict clean.

## [1.2.0-dev65] - 2026-08-19 - Connection Resilience: Connection Repair Strike Limit Alignment

### Summary

Increased connection error repair threshold to ten consecutive poll failures to avoid transient false alarms.

Found while aligning the **Under the Hood** sections of this README against `zte_router_5g`'s. The two documents described the same Repair at different thresholds, and checking which was right showed the code was the one out of step.

### Fixed

- **The "router is not responding" Repair was raised on the fourth consecutive failure, not the tenth.** It sat unguarded in the timeout branch of `_async_update_data`, so it fired in the same poll that marked every entity `Unavailable` — telling the user nothing the unavailable entities had not just told them. The README's Repairs table already said ten, and the note directly beneath it said the panel "stays quiet until a problem has clearly stopped fixing itself", which the behavior contradicted.
- **Now gated on a new `REPAIR_CONN_STRIKE_LIMIT = 10`**, matching `zte_router_5g`. At the default 180-second interval that is about half an hour of continuous failure before the Repairs panel speaks. Deliberately well above `FETCH_STRIKE_LIMIT`, and the constant's comment says why.

### Changed

- **`README.md`** — the Repairs note now states the tenth-failure threshold and the half-hour it implies, rather than leaving "clearly stopped fixing itself" undefined.
- **`README.md`** — new FAQ entry, **A "Router is not responding" Repair has appeared**, matching the one `zte_router_5g` already carried. Its checks are worded for this integration: Huawei's repair text does not name the configured address, so it does not tell the user to compare it.
- **`README.md`** — Session Handling now says the integration "logs back in and retries it immediately, so the action still completes". It previously said it re-authenticates "on the next attempt", which understated it: `_execute_with_retry` re-logs in and re-runs the call inside the same request, and the coordinator does the same for a mid-fetch expiry.

### Notes

- **Recovery Path Resilience**: The recovery path needed no change. The delete runs whenever `consecutive_failures > 0`, so the Repair clears correctly whether or not it was ever raised.
- **Test Seeding & Suite**: One existing test now seeds `consecutive_failures` to nine so it still reaches the raise; a new test asserts that nine failures produce no Repair while the update still fails. Suite **849 passing**, coverage **100% line and branch** with the `fail_under` gate satisfied, ruff clean.
- **Not run for this change**: mypy, and the assertion audit.
- **Out of Scope Review Items**: Two `README.md` items found in the same review are **not** fixed here: the Session Handling intro repeats its own first detail sentence verbatim, and Huawei has no counterpart to ZTE's "Polling Loop" bullet.

## [1.2.0-dev61] - 2026-08-19 - Sensor Configuration: Transmit Power Guard Band Removal

### Summary

Removed invalid numeric guard bands from compound string transmit power sensors.

The sensor manifest check flagged `sensor.huawei_5g_signal_lte_transmit_power` and `sensor.huawei_5g_signal_5g_transmit_power` as declaring limits (`min=-30`, `max=40`) against a non-numeric live state — `PPusch:10dBm PPucch:11dBm PSrs:18dBm PPrach:21dBm`. The flag was correct, and the limits should never have existed.

### Fixed

- **`min_limit` and `max_limit` removed from both transmit-power sensors.** They are **text sensors** — no `native_unit_of_measurement`, no `device_class`, no `state_class` — and on this hardware the router reports a compound string naming each channel rather than a single figure. A numeric plausibility band was never appropriate for either.
- **The band could never fire, so it described the sensors wrongly while doing nothing.** The generic guard in `native_value` casts with `float()` and passes non-numeric values through untouched. That behavior is shared by every sensor and is not the problem; the two `about` notes and code comments explaining that the band "applies only to the single-number case" were rationalization written after the fact for these two entries, and they are gone with it.
- **`docs/value_min_max.md`** — both table rows removed, with a `v2.1.0` entry recording why.

### Notes

- **The provenance matters, because the reconciliation ran backwards.** `docs/value_min_max.md` had documented a `-30`/`40` band on both sensors since before either existed in code. `[1.1.3-dev14]` found the discrepancy and resolved it by **adding the band to the code**; the correct resolution was to delete the false claim. That document's own v2.0.0 entry records the discrepancy plainly — "it documented guard bands on Transmit Power and 5G Transmit Power that did not exist in the code" — and then implemented them anyway.
- **`zte_router_5g` was not the source.** It has no transmit power sensor at all, so this was not an artefact of porting.
- **What the `about` notes keep** is the half a user needs: this hardware reports a compound per-channel string, passed through unparsed rather than half-parsed. The 5G note now says so directly instead of only referring to the LTE one.
- **Numeric Metric Retention**: `sinr` and `nr_sinr` also carry `min_limit=-30` and are untouched — both are genuinely numeric.
- **No tests, linting or coverage run for this change**, by instruction. The sensor manifest check should stop flagging both entities, since the declaration it objected to no longer exists.

## [1.2.0-dev59] - 2026-08-19 - Hardware Verification: Script Reporting and Contention Coverage

### Summary

Added markdown report generation and concurrency contention verification to the hardware check script.

The owner said plainly that he had no confidence in `scripts/hardware_check.py`, in either tier, **because it did not report out**. That was correct: it printed results to stdout and kept them in a list, and wrote nothing anywhere. No run could be examined afterwards, so every result it produced was a claim rather than evidence.

Two checks also turned out not to be running, and one long-standing statement about the router turned out to be wrong.

### Added

- **Every run files a report, in both tiers, from a `finally`** — so a run that aborts half way still leaves what it had, which is when it matters most. `.reports/hardware_check_<ts>.md` carries verdicts and non-identifying evidence. `.notes/local_only/hardware_check_detail_<ts>.md` carries the identifying values — the SIM's own number, message text — and is written **only** when a check captured one, so a clean run leaves no empty file nobody knows is empty. Both directories are already gitignored.
- **Skips are recorded as rows.** `Report.skip()` printed and returned; a skipped check therefore left no trace, and afterwards was indistinguishable from a check nobody had written.
- **A write-coverage table in the report**, built from `scripts/write_classification.py`, so "what was not checked" is answerable from the report rather than by reading the script.
- **`ha_contention` — the reported failure, reproduced.** Every other check calls the API object directly: one caller, no coordinator, no contention. The `[1.2.0-dev56]` deadlock needed a write competing with a live poll, which exists only inside a running Home Assistant. The check changes Preferred Network Mode over the REST API, presses Refresh **immediately**, then asserts the entity is neither `unavailable` nor stale, and restores the mode. Against the pre-fix code it would have failed. The token is read from `.notes/ha_restart/token.txt`, never from `.storage/auth`, and never reaches either report.
- **Home Assistant's error log is diffed across that check**, and the integration's own warnings and errors reported. Verifying against the device cannot see what the host logged. No debug level is required: the outcomes that matter are `WARNING` and `ERROR`.
- **`net_mode` added to the read-back check.** Nothing had ever confirmed the router returns `NetworkMode` in the shape `confirm_write` compares — a renamed or missing key would have made every network-mode write report *unverified* for ever, with nothing erroring. Confirmed present on 2026-08-19.
- **Every check records its evidence**, including restores. Only *failed* restores left a row before, so a report showing nothing meant either a clean restore or a check that never got that far.

### Changed

- **The guest-WiFi check no longer skips itself.** It was gated on the WiFi radio being on, and the radio is normally off on the reference unit — so the one write touching an **open, unauthenticated** network was the least exercised in the set. It now turns the radio on, runs the toggle, and puts both back, each step its own row. Verified working the same day.
- **The network mode is restored, and the restore is verified.** The check used to print "set it back yourself". The reasoning was that a mode the serving cell handles poorly might not come back on its own; that does not survive inspection, because the router is reached over the LAN and the LAN is not carried by the cellular mode. This was a breach of `dev_standards` §22's existing "restore in a `finally`" rule, not a gap in it.
- **`--debug` is console noise only.** The write-confirmation outcome is now captured from the integration's own log records and reported as a check whether or not the flag is set. An opt-in flag that changed what got *verified* made the default run the weaker one.

### Fixed

- **"The router always answers `-1` on a network-mode write" was false.** Recorded as unconditional since `[1.2.0-dev42]` and repeated in four places. On 2026-08-19 the check wrote `03` from `00` and the router accepted it outright, with no `-1`. The 2026-08-16 observation was the other direction. Direction, starting mode and radio state are all candidates for what decides it and **none has been isolated**. Corrected in `api.set_net_mode`, `select.py`, `docs/DEVELOPMENT.md` and `docs/huawei_how_to_access.md`; the changelog entries that recorded it are left as written, being true records of what was known at the time.

### Notes

- **The `-1` path is monitored, not chased.** It is covered by a unit test that was observed failing against the pre-fix code, and the hardware check reports which of the three outcomes fired on every run. There is no known way to provoke `-1` on demand, so no run should be assumed to have exercised it.
- **Cross-Project Standards Chore**: Six rules went into `dev_standards` §22 (**1.27.0**) and cross-project chore **C-018** was raised for `zte_router_5g` and `unifi_network_monitor`, both of which have the same script. `wifi_ssid_monitor` has none. **Recorded only — no work was done on any other project.**
- **Suite Status**: Suite **848 passing**, coverage 100% line and branch, ruff and mypy strict clean.

## [1.2.0-dev58] - 2026-08-18 - CI and Test Infrastructure: 100% Coverage Threshold Enforcement

### Summary

Enforced strict 100% test line and branch coverage threshold in pytest configuration.

Closes cross-project chore **C-007**, which had sat outstanding in every column.

### Changed

- **`fail_under = 100` added to the coverage configuration.** Until now the coverage task printed a percentage and **exited zero whatever that percentage was**, so the figure was trustworthy only while somebody read it every time. This project has already paid for that: `[1.2.0-dev47]` is titled *"Coverage Back to 100%; the New Code Was Untested"* — two dev versions shipped largely untested code, coverage fell to 99%, and it was found later by a pass that went looking rather than at the moment of the drop. The threshold records the standing state rather than raising the bar.
- **Edited in `dev-workbench/workbench/python/pyproject.toml` and re-synced**, never in this repository: `pyproject.toml` and `setup.cfg` are synced files and carry a header saying so. `sync_shared_files.sh` was run for **this project only**.

### Notes

- **Verified in both directions**, per `dev_standards` §11's "prove it fails" bar rather than assumed from the setting's presence. Full suite: `Required test coverage of 100.0% reached`, exit `0`. A deliberately partial run: `FAIL Required test coverage of 100.0% not reached. Total coverage: 16.35%`, exit `1`.
- **The template change is family-wide, and the other three projects adopt it when they next sync** — without being asked, and with a red coverage task on the first run if any of them is not actually at 100%. Recorded in the `C-007` detail block so it is read before, not discovered after. **No other project was touched.**
- **Setup Config Sync**: `setup.cfg` is rewritten by the sync with the same content and LF endings; there is no content change in it.
- **Suite Status**: Suite **848 passing**, coverage **100% line and branch** — now enforced.

## [1.2.0-dev57] - 2026-08-18 - Concurrency and Resilience: Bounded Writes and Salvaged Polls

### Summary

Bounded API write operations, added inter-endpoint poll deadlines to salvage partial data, and improved probe diagnostics.

The follow-on sweep from the `[1.2.0-dev56]` network-mode deadlock. `dev56` fixed the defect and the recovery gap it exposed; this closes the residual hole, corrects one thing `dev56` got wrong, and writes the findings into the shared standards — where two of them turned out to originate.

Plan and evidence: `.notes/issues/login_lockup_202608/`, §13.

### Added

- **Write paths are bounded by `WRITE_TIMEOUT` (120 s).** The residual hole `dev56` left: no write had an outer timeout, and `asyncio.to_thread` cannot be cancelled, so a write whose worker never returned held the API lock with **nothing able to release it** — every other caller then failed at `LOCK_TIMEOUT` in turn while the integration stayed unusable until a reload. Cancelling the await unwinds through `_locked`, whose `finally` frees the lock, so the cost is one write rather than the session. **Expiry is reported as unverified, not failed**: the command reached the router and may well have applied, so `_write_deadline` logs and returns rather than raising — Section 22's third outcome, and the same reasoning `confirm_write` uses for `None`.
- **The fetch enforces its own `FETCH_DEADLINE`, checked between endpoints.** `FETCH_TIMEOUT` is imposed from **outside** the work, so it can only abandon a poll — never stop it, never salvage it — and abandoning orphans the worker *and* discards all 26 endpoints already collected. The fetch now returns what it has; `device_information` is fetched first, so the critical block is always present, and skipped endpoints flow into the existing degraded-capabilities machinery instead of being thrown away. **Neither timeout constant changed.** `FETCH_DEADLINE = FETCH_TIMEOUT - REQUEST_TIMEOUT` makes the two coherent by construction — the deadline is checked between endpoints, so one request may still take its full timeout afterwards — and turns `asyncio.timeout(FETCH_TIMEOUT)` into a backstop that should never fire.
- **`probe_liveness` has a third outcome.** A router that refuses a second session is answering — it has to be, to refuse — so returning `False` reported a live router as unreachable, inverting the verdict the probe exists to give. `None` now means undetermined; the connection is rebuilt anyway, because one we cannot vouch for is worth replacing, and Integration Health says the question is open rather than blaming either end. This hardware permits one login, so the case is real; a fresh login was nonetheless measured succeeding in 0.04 s during the lockup, so it remains the narrow path.
- **`hardware_check.py` gained a per-check timeout and a `--debug` flag.** Against the `dev56` deadlock the script would have hung the run with **no report written at all** — the operator sees it stop and learns nothing, which is the worst outcome for the one tool that exists to catch exactly that. A stall is now a named failure; reboot keeps its own larger budget. `--debug` surfaces the integration's own logging, because the script verifies from the device and therefore passes whether the write confirmation returned `True` or `None` — correct for testing the router, but it left the confirmation path with no hardware verification at all.

### Changed

- **The `self_recovered` repair is removed — a partial back-out of `dev56`.** Section 19 says to keep repairs to the few conditions a user can act on, and a card announcing that the integration already fixed itself is not one. The `WARNING` log with its probe timings and the Integration Health issue text carry the same information without a dismissal chore.
- **The two hardcoded `3`s in `coordinator.py` are now `FETCH_STRIKE_LIMIT`.** `_compute_health` already used the constant; the hold-last-values paths did not, so changing it would have moved one and not the other. The one-poll offset is deliberate and now says so at the site: health reports `error` on the third failure, entities go unavailable on the fourth.

### Notes

- **`dev_standards.md` 1.26.0 and `code_review.md` v1.2.0 were updated, and both were contributors to the original defect rather than bystanders.** §22 required writes to be serialized **and** confirmed by a read-back without saying the two must not nest — following both literally deadlocks a non-reentrant lock. §8 mandated the coordinator timeout and was silent on the cleanup that cancellation skips. §8 also gained the internal-deadline rule, §11 the rule that a mock must not sit on the seam under test, and §22 two hardware-script rules: re-run after any change the script's own findings caused, and give each check a timeout. `code_review.md` §6 was named for re-entrancy and covered no lock re-entrancy at all.
- **Cross-project chores `C-016` and `C-017` are recorded only.** No work was carried out on ZTE, UniFi or WiFi, and none is authorized.
- **Suite Status**: Suite **848 passing**, coverage **100% line and branch** (measured), ruff lint and format clean, mypy standard and strict clean, assertion audit 0 of 712, prettier and markdownlint clean.
- **Still unverified on hardware**: the restructured `set_net_mode` read-back has not been exercised against the router since `dev56`. It is the top item for the next attended run, with `--debug`.

## [1.2.0-dev56] - 2026-08-18 - Concurrency and Resilience: Network-Mode Deadlock Fix and Session Recovery

### Summary

Resolved non-reentrant async lock deadlock during network mode write-confirmation readbacks and added session socket teardown.

**Changing Preferred Network Mode took the integration fully offline until Home Assistant was restarted, every time.** The router remained reachable throughout — from its own web GUI, from the host, and from inside the container. Measured while wedged: TCP connect 20 ms, a fresh login 0.04 s, a fresh full poll 1.09 s across 26 blocks, container up 24 hours with no restarts. Nothing was wrong with the router, the network or the container.

`api.set_net_mode` held `self._lock`, and on the router's `-1: Unknown` answer called `confirm_write` → `read_back`, which opens with **the same lock**. `asyncio.Lock` is not reentrant, so the task waited on a lock it already held and never returned — and never released it, so every later poll, Refresh press and write queued behind it and died at the coordinator's 30-second timeout, permanently. **This fired on every mode change on this hardware**, because the router always answers that write with `-1`. Introduced in `[1.2.0-dev43]` / `[1.2.0-dev46]`.

**830 passing tests missed it because all four `-1` tests patched `confirm_write` with an `AsyncMock`** — the stub sat exactly where the bug lived, so `read_back` was never entered. The regression test added here drives the genuine read-back, and **was confirmed to fail against the pre-fix code** before the fix was written.

### Fixed

- **The read-back now runs with the lock released.** `set_net_mode` records that the write answered `-1`, exits the locked block, then settles and confirms. `switch.py` had the correct shape all along: confirm from the entity, after the API call has returned. The `-1`-means-applied semantics, the `NET_MODE_SETTLE` wait, the three distinct outcomes and the re-raise of the original exception on a refusal are all unchanged.
- **`_reset_client` closes the HTTP session** instead of only dropping two references. `huawei_lte_api` holds a pooled `requests.Session`; leaving it to the garbage collector is why two of the three sockets to the router sat in `CLOSE_WAIT` — the router closes its end while re-registering the radio, and a dead connection stayed eligible to be handed back out of the pool.

### Added

- **Re-entry raises instead of hanging.** All fourteen lock sites now go through `_locked(operation)`, which tracks the holding task and raises `RuntimeError` naming the operation when the same task re-enters. A hang is undiagnosable from outside and survives until a restart; an exception names the file and line on the first press. Ordinary contention from another task still queues, as it always did.
- **Lock acquisition is bounded** by the new `LOCK_TIMEOUT` (60 s), raising `HuaweiConnectionError` naming the operation. Sized above the longest legitimate hold — a full poll inside `FETCH_TIMEOUT` — with 30 s of headroom, so a slow-but-working router is never failed by it.
- **The coordinator invalidates the connection on `TimeoutError`.** This is the change that fixes the class rather than the instance: `asyncio.timeout` lives in `coordinator.py` and cancels the await from **outside** `api.py`, so none of that module's `except` blocks run and none of its `_reset_client()` calls fire. Any hang inside `get_data` previously left the API object holding a wedged client for ever.
- **A liveness probe that says which end is at fault.** Once the strike budget is spent, one cheap call on a brand-new connection, not holding the lock and rate-limited to once per exhaustion — this router permits one login, so a probe per poll would cause outages rather than diagnose them. A fresh connection that answers while the pooled one fails means the fault is ours: the connection is rebuilt, the timings are logged side by side, and a new `self_recovered` repair is raised and auto-cleared on recovery. Both failing is the ordinary outage, and that messaging is unchanged.
- **Integration Health now names the side at fault**, so a wedged session and a switched-off router no longer read identically.

### Is this plan enough — the audit

1. **Other re-entrancy paths: none.** All fourteen locking methods were walked mechanically for self-calls that re-enter; every one reaches only `_execute_with_retry`, `_ensure_client`, `_reset_client` or `_band_arguments`, none of which take the lock. `confirm_write` has exactly two call sites — `api.set_net_mode` (now outside the lock) and `switch.py:191` (an entity, never holding it). The runtime guard covers anything added later.
2. **Thread orphaning is not bounded, and the two constants are not coherent.** `asyncio.timeout` cancels the await but cannot cancel `asyncio.to_thread`, so a timed-out fetch leaves its 26 synchronous calls running. With `REQUEST_TIMEOUT = 10` per request and `FETCH_TIMEOUT = 30` for the batch, a router slow enough to take 2 s per endpoint blows the batch budget while every individual request behaves — one orphaned thread per poll, indefinitely. **Not changed here, as instructed.** The correction is to raise `FETCH_TIMEOUT` above the realistic worst case rather than lower `REQUEST_TIMEOUT`, since the measured poll is 1.06 s and a bound that a healthy router can cross is the wrong bound. **Parked for a decision.**
3. **State surviving a rebuilt client.** `_last_activity` is reset on the next successful call and is harmless. `_endpoint_strikes`, `fired_sms_hashes` and `projection_cache` survive **deliberately** — they describe the router and the data, not the connection, and clearing them would re-fire old SMS events and re-warm a memo for no reason. `supported_net_modes` also survives deliberately: it is static configuration read once at setup. No accidental survivors were found.
4. **The health sensor would now have said something useful.** During the lockup it reported only "no successful update", which is what a switched-off router reports. It now carries the probe's verdict — that the router answered a fresh connection while this integration's own session did not.
5. **Still only recoverable by restart: nothing found, and it was checked.** Re-entry raises, contention is bounded, a timed-out poll rebuilds its connection, and a wedged-but-reachable state is detected and recovered. The one unbounded resource left is the orphaned worker thread in item 2, which leaks rather than wedges — it cannot block a later poll, because that poll now runs on a fresh connection.

### Notes

- **Suite Status**: Suite **844 passing**, coverage back to **100% line and branch** (measured, not assumed), ruff lint and format clean, mypy standard and strict clean, assertion audit 0 of 708.
- **Reference Plan**: Plan and evidence: `.notes/issues/fix_lockup_improve_robustness_20260818.md`.

## [1.2.0-dev54] - 2026-08-17 - Diagnostic Health: Severity Enum and Strike Constant Alignment

### Summary

Aligned diagnostic severity values (`ok`, `degraded`, `warning`, `error`, `unknown`) and split strike limit constants with sibling integrations.

From `sync_check_projects` 2026-08-17, items B.1 and B.2. Both are cross-project alignment rather than defects here — nothing was wrong, and two integrations in one family were naming the same things differently.

### Changed

- **`severity` now uses the family's five values**: `ok`, `degraded`, `warning`, `error`, `unknown`. This project reported `None` / `warning` / `error`, collapsing two distinct states into one. **`degraded` means a capability was lost while the core still works; `warning` means the data that did arrive may be wrong** — different user actions, and reporting both as `warning` said less than the integration knew. Drift outranks degradation, since doubting a reading is worse than knowing one is missing.
- **`severity` is never `None`.** It is `"unknown"` at construction and `"ok"` when healthy. The other three attributes are legitimately empty when nothing is wrong and Home Assistant renders an empty list as a blank cell, so `None` showed the user **"Unknown" beside three blanks — indistinguishable from a sensor that never populated**. A literal `ok` beside three blanks is unambiguous. The tempting alternative, writing "No issues" into the lists, was rejected: they are `list[str]`, and any automation filtering on `| count > 0` would break silently.
- **A failed health computation now reports `error`, not `warning`.** Section 19 defines `error` as a total outage **or** a verdict that cannot be computed, and this sensor failing to assess itself is the second.
- **`HEALTH_STRIKE_LIMIT` split into `FETCH_STRIKE_LIMIT` and `HEALTH_DRIFT_STRIKE_LIMIT`**, both `3`, matching `unifi_network_monitor` and `wifi_ssid_monitor`. One constant was doing two jobs: counting consecutive failed polls, and counting how long a capability must be missing across successful ones. They share a value today and measure different things, so either could move without the other.

### Notes

- **`dev_standards.md` §19 was updated first, at v1.25.0**, because `severity` is a published contract that user templates compare against. Naming the attributes without naming their values had left all four projects compliant and mutually unintelligible — `zte_router_5g` `ok`/`degraded`/`warning`/`error`/`unknown`, this project `None`/`warning`/`error`, `unifi_network_monitor` `None`/`moderate`/`serious`, `wifi_ssid_monitor` `None`/`minor`/`serious`. **ZTE's vocabulary was adopted as both the earliest and the most expressive**; UniFi and WiFi still have to move.
- **`README.md` Severity Attributes**: `README.md`'s published attribute table now lists all five values, and tells automation authors to test `severity` rather than whether the lists are empty.
- **B.3 from the same report is fixed too**: the public `CHANGELOG.md` `[1.2.0]` header carried no descriptive title, which `changelog_format.md` §2 requires. Done by the owner.
- **Suite Status**: Suite **830 passing**, ruff and prettier clean, assertion audit 0 of 694. Three shared `x_project` records were settled alongside this — `about_list_generator.md` gained its mandatory status table, `device_registry_2026_08.md` left the queue with Huawei's cell normalized to `DONE`, and chore `C-008` closed. Those are outside this repository.

## [1.2.0-dev53] - 2026-08-17 - Documentation: Accuracy Reconciliation and Stale Guidance Cleanup

### Summary

Reconciled documentation against actual implementation details and cleaned up obsolete guidance notes.

`doc_update` run after twelve changelog entries in one session. No new code. The valuable half was the staleness sweep — documents that were correct when written and had since become false, which purely additive checking never finds.

### Fixed

- **`AGENTS.md` carried a "Known Open Issue" that was fixed two days earlier.** It stated the eight `FREQUENCY` entities could not show the HA unit selector and that investigation had "ruled out … presence of `state_class` as root causes". **`state_class` was the cause** — `device_class=FREQUENCY` plus `state_class=MEASUREMENT` routes an entity through long-term statistics, and that path does not surface the selector. Removing it from all eight fixed them. The section now records the resolution and points at chore `C-012`, which carries the same finding for the siblings with the warning that ZTE needs the **opposite** fix.

  > **Correction, 2026-08-26.** The `state_class` root cause asserted here is wrong; the selector is controlled by the `device_class`. See `AGENTS.md` and chore `C-012`.

- **`AGENTS.md` pointed at that issue as a live roadmap item**, and it had been deleted from `ROADMAP.md` as a completed chore. The pointer now states the features-only rule and names where chores live instead.
- **`docs/DEVELOPMENT.md` still said network mode has no read-back reader.** True when written; it gained one at `[1.2.0-dev43]`. The bullet now records why the original exclusion was right but drawn too widely — re-registering the radio makes answers unreliable **for a while**, not permanently — and that the router answers the write itself with `-1` while applying it.
- **`docs/huawei_how_to_access.md` listed `net.net_mode_list` under "Readable, never reviewed"** with the note "could validate the Network Mode select". It is adopted: read once after login, and its `AccessList` is the select's option list. Moved to the polled section as the one endpoint read but **not** polled, with the observation that acting on that note is what surfaced `08`.

### Added

- **`docs/huawei_how_to_access.md`: `-1: Unknown` in the error-code table**, which had only `100002`, `100003` and the auth codes. `-1` is the one code that means opposite things — a genuine refusal from `net.reconnect()`, and an **applied** change from `net.set_net_mode()` — so the entry says never to treat it as a refusal on its own.
- **`docs/huawei_how_to_access.md`: `set_net_mode` takes bands as well**, why they now come from the router rather than `LTEBandEnum.ALL`, and that `08` is 5G Only with the library enum having no 5G member at all.
- **`docs/DEVELOPMENT.md`: three pitfalls this session produced and never recorded.** `_unrecorded_attributes` is **not** unioned across the class hierarchy, so a mixin's keys do not reach a subclass that assigns its own — six subclasses here were silently writing a static note to history on every state change. A string split mid-word ships a defect **no `grep` can find**, because the broken text never appears on one source line; four such words reached users in entity notes. And **100% coverage is compatible with tests that assert nothing** — two tests added to close a coverage gap did close it while checking nothing, so both audits are needed.

### Notes

- **`README.md`, `ROADMAP.md` and `proj_structure.md` needed no changes.** `proj_structure.md` was reconciled against the filesystem in both directions — nothing listed that does not exist, nothing on disk missing from it. README entity counts verified at both mentions.
- **`DEVELOPMENT.md` was thinner than the session warranted**, which is what prompted the extra pass: fourteen entries, none covering the three pitfalls above. The success patterns had been kept current; the pitfalls had not.

## [1.2.0-dev52] - 2026-08-17 - Test Quality: Assertion Audit and Concrete Verification

### Summary

Added concrete assertions to hollow tests in network mode suite to eliminate zero-assertion test passes.

Caught by **Validate All → Tests: Assertion Audit**, which failed with two tests not on the allow-list. Both were added at `[1.2.0-dev47]`, in the commit whose entry says coverage was restored to 100%.

### Fixed

- **`test_set_net_mode_treats_minus_one_as_applied_when_the_readback_agrees`** and **`test_set_net_mode_unverified_readback_does_not_raise`** awaited `set_net_mode` and checked nothing, passing on "did not raise". Real assertions added: the first now checks the write was attempted, that it **waited `NET_MODE_SETTLE` before reading** — reading immediately is the failure the old `no_confirmation` reason was really describing — and that the read-back targeted `net_mode` for the mode requested. The second checks the read-back ran and that an unverified write **warns**, with wording saying the change may have applied rather than implying it failed.

### Notes

- **Not allow-listed, and that was the right call.** An allow-list entry would have recorded the gap rather than closed it, on the same day plan item 10 took this project from four zero-assertion tests to zero. Audit now reports **0 of 694**.
- **Coverage vs Assertion Purpose**: The two were written to close a coverage gap, and they did — coverage counts a line as covered when it executes, whether or not anything checks the result. **Coverage and assertion count measure different things, and passing one says nothing about the other.** Both tests ran the code they targeted; neither would have failed if the behavior had been wrong.

## [1.2.0-dev51] - 2026-08-17 - CI & Tooling: Python Typing Update Removal and Drift Auditor Citations

### Summary

Dropped python-typing-update tool and added upstream source citations to tool drift checker.

### Removed

- **`python-typing-update`**: Completely dropped across the toolchain (`version_matrix.json`, `version_matrix.md`, `Dockerfile`, `.pre-commit-config.yaml`, `tasks.json`, `check_tool_drift.py`, documentation, and tests). All typing modernizations (`list[]`, `dict[]`, `X | Y`, `from __future__ import annotations`, type-checking imports) are natively enforced by Ruff (`UP`, `PYI`, `TC`, `FURB` rules in `pyproject_common.toml`).

### Added

- **`check_tool_drift.py` Upstream Footnotes**: Added compact source tags to the `HA Core dev` column (`[pc]` for pre-commit, `[req]` for requirements_test.txt, `[cmp]` for target HA version compatibility resolver, `[pypi]` for PyPI latest) and appended a clear legend below the table for full upstream reference transparency.
- **Unit Tests**: Added `test_main_upstream_source_tags_and_legend` to `tests/test_check_tool_drift.py`.

### Changed

- **`sync_projects.ps1`**: Deployed updated matrices, tasks, and pre-commit configurations across all workspace integration projects.

## [1.2.0-dev50] - 2026-08-17 - Architecture and Roadmap: Client Tracking Opt-Out and Poll Timings

### Summary

Assessed setup options for client tracking opt-out and measured live endpoint polling costs.

Documentation only — no code change. The `setup_cleanup_options.md` porting guide had never been assessed for this project; its three capabilities all read "Not assessed". Assessed against source, and the result is two `N/A` with reasons and one live candidate.

### Added

- **`docs/ROADMAP.md`: *Opt out of client tracking at setup*** under Maybe, ⭐⭐. A single toggle that turns off the Clients group — no `device_tracker` entities, no Total/Wired/WiFi Connected sensors, and two fetches skipped.
- **The poll was measured rather than estimated**, because the guide's whole rationale for group toggles is that disabling one "skips the API calls that feed them". Three consecutive polls through `get_data()` on the reference H165-383: **26 endpoints, fetched sequentially, in 1.05 / 1.06 / 1.07 s — about 41 ms each, a ~0.6% duty cycle at the default 180-second interval.** Dropping a two-endpoint group therefore saves **~80 ms every three minutes**, 0.04% of the interval. **26 endpoints sounds alarming and is not**, and the entry says so explicitly so the number is never again used as an argument on its own.
- **Privacy Surface Rationale**: The entry rests on the two things a toggle can serve and per-entity disabling cannot: Clients is the integration's **privacy surface** — a MAC, hostname and IP per client, created and populated whether or not the entity is enabled — and the **only group whose entity count is unbounded**. It records that neither reason is poll time, and that the entry would not exist if the endpoint saving were the case for it.
- **Why SMS and WiFi are excluded** is stated rather than left implicit: HA's own per-device disable already hides them, `README.md` documents that under *Tailoring What's Monitored*, and their entity counts are fixed at 18 and 7. What remains is the 80 ms.
- **Tracker Retirement Dependency**: Dependency recorded on *Retire long-unseen device trackers* — both address the same entity sprawl from opposite ends, and shipping one without deciding the other risks two overlapping mechanisms.

### Fixed

- ***Retire long-unseen device trackers* still asserted that clients are retained "at least four months".** That figure came from the owner's observation, not from measurement here, and should not have been written as a project fact. It now reads "long after they have gone". One instance survives in the `v3.0.0` version-control row, left because rewriting a historical record to remove a claim is worse than the claim.

### Notes

- **Shared Documentation Sync**: Three shared documents were corrected alongside this, outside this repository: `setup_cleanup_options.md` carries the Huawei assessment and the same measurements, worded to travel — an assessment that stops at the endpoint count will reach the wrong answer on any of the four projects. `device_registry_2026_08.md` still listed Huawei as **EXPOSED** with no `_compat.py` and predicted sub-devices detaching at HA 2027.8, closed by plan item 2 four days ago. `test_quality_metrics.md` still showed 11 partial branches and 4 zero-assertion tests outstanding, both closed by plan items 9 and 10.
- **`1.2.0-dev48` has no entry here.** It was committed before `[1.2.0-dev47]` despite the higher number, and its own changelog edit did not include one.

## [1.2.0-dev47] - 2026-08-17 - Test Coverage: Full Line and Branch Coverage Restoration

### Summary

Added unit tests covering network mode methods in api and select modules to restore 100% line and branch test coverage.

**Found while checking something else.** Verifying the `x_proj_checks` branch-coverage row meant running coverage, which reported **99%** — a standard this project had held all week. Both gaps were introduced by `[1.2.0-dev43]` and `[1.2.0-dev46]`, and neither of those entries mentions coverage, because it was never run before claiming them clean.

### Fixed

- **`api.py` 91% → 100%.** Twenty-two uncovered lines across the two new methods. `get_supported_net_modes` had no test at all: not the `AccessList` read, not the bare-string form a single-mode router may return, not the four unusable-answer shapes that must yield `None` rather than an empty list, not the swallowed failure. `set_net_mode`'s `-1` branch — the whole point of `[1.2.0-dev42]` — was equally untested: applied-and-confirmed, genuinely refused, unverified, and a non-`-1` error re-raised. **Nine tests added.** The band-argument tests written at the time covered the easy half and left the logic that carries the behavior uncovered.
- **`select.py` 97% → 100%.** `_label_to_code`'s final `return "00"`, reached only by a label matching no known mode — unreachable through the UI, which submits only options the entity published, and there so a malformed service call cannot send an arbitrary string to the radio.

### Changed

- **`status_plan.md` item 29 closed.** It read "`readme_review` mechanical half **Done; accuracy half NOT run**" and had been true since `[1.2.0-dev9]`. The Full run at `[1.2.0-dev45]` closes it, and the row now records what the accuracy half actually found.

### Notes

- **Suite 818 → 830. Coverage 100% line and branch, 0 partial branches**, measured rather than assumed.
- **Coverage Standard Lesson**: The lesson is narrow and worth keeping: two changelog entries this week asserted "ruff and mypy clean" as though that were the standard. It is not — this project's bar is 100% line and branch, and neither entry had checked it.

## [1.2.0-dev46] - 2026-08-17 - Controls: Network Mode Option List Startup Ordering

### Summary

Ordered supported network mode discovery prior to initial coordinator state publication to prevent dropdown option lag.

`[1.2.0-dev43]` made the network-mode options come from the router. They did not reach the user: the dropdown still showed nine entries through two restarts and a reload. **The list was correct in memory the whole time and was written to state before it existed.**

### Fixed

- **The accepted-mode list was read after `coordinator.async_refresh()`, which is the call that makes every entity write its state.** So the first state write carried the fallback options, the correct list arrived a moment later, and nothing wrote again until the next scheduled poll — three minutes at the default interval. The read now happens **before** the refresh. It keeps its own `try`, because it must never be able to prevent a data fetch; an intermediate revision read it first with no guard and a failure took the whole initialization down.
- **`README.md` listed Scan Interval and Pause Polling as Configure options.** `_edit_schema` in `config_flow.py` holds four fields — Name, Host, Username, Password. The two polling controls persist *into* `entry.options` because their number and switch entities write there, which is what made them look like dialog fields. The table now matches the dialog, in the order it renders them, and the password row states that blank keeps the current value rather than clearing it.

### Added

- **`tests/test_init.py::test_supported_net_modes_is_read_before_the_first_refresh`** — asserts on **call order** (`login`, `modes`, `refresh`), not on the resulting value. The value is correct either way; only the timing was wrong, which is exactly why every existing outcome test passed. **Verified by swapping the two lines and confirming that this test, and only this test, failed.**
- **`tests/test_init.py::test_a_failed_mode_list_read_cannot_block_the_first_refresh`** — the second half of the constraint. Read it first, and never let it stop what follows; only one of those two was previously covered.
- **`docs/DEVELOPMENT.md`**: a Success Patterns entry covering the whole chain — why the list comes from the router, why it is a property rather than fixed at setup, why the ordering matters and why the guard is still needed. Two Technical Debt entries record the risks rather than burying them: the band arguments on a mode change rest on one device's evidence, and the mode list is read once per run with no retry.

### Notes

- **Three attempts to get this right, each fixing a real defect introduced by the previous one**: read at setup (no client yet — platforms are forwarded before login), read before the refresh with no guard (a failure aborted initialization), read after the refresh (published too late). The common cause was reasoning about Home Assistant's entity lifecycle instead of reading it. The answer came from `SelectEntity`'s source: `options` is a `cached_property` but a plain property on the subclass overrides it, and `capability_attributes` is uncached — so the mechanism was always sound and the question was only ever *when state gets written*.
- **What was ruled out first, by measurement rather than argument**: the loaded code was byte-identical to the workspace; `net_mode_list()` answered `["00", "08", "03"]` against the live router both before and after a full 26-endpoint fetch, so the documented session-degradation trap did not apply.
- **Reload Self-Correction**: A failed read self-corrects on the next restart or reload — the fetch lives in `async_setup_entry`'s background task, and a reload builds a fresh coordinator. It does **not** self-correct on a poll.
- **Suite Status**: Suite **816 → 818**, ruff and mypy clean.

## [1.2.0-dev45] - 2026-08-17 - Documentation: README Accuracy and Entity Count Reconciliation

### Summary

Reconciled README entity totals, strike timing details, and diagnostic limitation statements with current release state.

`readme_review` run in Full mode against the 1445-line README. Twelve findings actioned, two rejected. Structure was sound throughout — all 20 internal anchors resolved, no two-codepoint emoji in any heading, all 19 code fences balanced and correctly tagged — so every finding was a stale factual claim rather than a formatting fault.

### Fixed

- **The sub-device entity table described an integration roughly 40 entities smaller than the one that ships.** Its figures summed to about 118 against a stated 159, having never been updated after the 38-entity expansion. Rebuilt from `all_sensors.md` and `about_attribute_list.md`, both reconciled against code by tests: System 48, Signal 58, Data 24, SMS 18, WiFi 7, Clients 4, with per-sub-device disabled counts and a pointer to the source document.
- **The 3-strike description had the wrong strike and an invented retry.** Failures one through three all hold last known values; the **fourth** marks entities unavailable. There is no immediate retry either — the next attempt is the next scheduled poll, so roughly twelve minutes at the default interval, not three quick tries. A user timing an outage against the old text would have misdiagnosed it.
- **"Offline devices may persist … for a short period."** Huawei routers keep clients listed long after they have gone, which is exactly why `cleanup_unused_entities` cannot remove them. The limitation now says so and points at the router's own web interface first, then the action.
- **Counts and labels**: "4 Actions" → five, System "2 Buttons" → three, "150+ entities" → 159. The master WiFi switch no longer claims to toggle "the primary 2.4 GHz and 5 GHz radios" — it switches the radios, not a named pair, and not the SSIDs.
- **Rate sensors are samples** taken at poll time, so traffic between polls is not seen; the usage totals are counters and miss nothing. One line, previously stated only in the entity `about` notes.

### Notes

- **Two findings were rejected by the owner, and both rejections were right.** Clear Traffic Statistics is not a limitation — zeroing counters is what the button is for. And "roughly 90 of the library's read methods are unavailable on this firmware" counts **library methods this integration never calls**; it has nothing to do with entities reading `unknown`, and presenting it as a limitation conflated the two.
- **Unchanged Findings**: Two further findings needed no change: the `about` section already carries a table of worked examples, and the device-tracker limitation was covered by the rewrite above.
- **Version Numbering Note**: `1.2.0-dev44` was never committed — the version number was skipped, not a missing entry.

## [1.2.0-dev43] - 2026-08-17 - Controls: 5G-Only Network Mode and Dynamic Option Discovery

### Summary

Added 5G Only mode mapping, queried supported network modes dynamically from hardware, and preserved cellular band selections.

Found by the owner setting **5G Only** in the router's web interface and watching the Home Assistant select go `unknown`. One symptom, four causes.

### Fixed

- **`08` — 5G Only — was missing from the mode table, so both entities read `unknown`.** The router reports `NetworkMode: '08'`; nothing mapped it. **The origin is `huawei-lte-api`'s `NetworkModeEnum`, which has no 5G member at all** — it ends at `MODE_4G_3G_AUTO` and predates 5G. This integration copied that vocabulary wholesale, which is how a 5G integration ended up unable to name the mode its own hardware was in. The library never constrained us: `set_net_mode` takes `networkmode` as a plain `str` and passes it through unvalidated, as its own docstring says.
- **The same mapping existed twice, in two modules, and both were wrong.** `select.py` held one copy and the Preferred Network Mode sensor held another inline. One cause, two `unknown` entities. Now a single `NETWORK_MODE_LABELS` in `const.py`.
- **The select offered eight modes, five of which this router rejects.** Options now come from **`net.net_mode_list()`**, read once at setup — the router publishes `AccessList.Access = ["00", "08", "03"]`, exactly the three its web interface offers. `docs/huawei_how_to_access.md` had listed this endpoint under "readable, never reviewed" with the note *"could validate the Network Mode select"*. That note was right and nothing had acted on it. A router that will not publish a list keeps a fallback set.
- **An unmapped code now renders `Unknown (nn)` instead of vanishing.** `network_type` has always done this, and its `about` note explains why: an unfamiliar reading should be information, not a silent gap. Had the select done the same, `08` would have surfaced on day one instead of reading as a dead endpoint. The `Unknown (nn)` form round-trips, so such a mode stays selectable.
- **A mode change no longer asserts band values from a library table.** `set_net_mode` sent `LTEBandEnum.ALL` and `NetworkBandEnum.ALL` on every write — constants never checked against the device. The reference H165-383 clamps them (after writing `ALL` it reports `LTEBand=7A0880800D5`, its own supported mask), so the assumption was invisible here; **a router that took the value literally would have had its band selection silently reset on every mode change.** The router's current bands are now read and handed straight back, asking it to keep what it has. The constants survive only as a fallback when that read fails.

### Changed

- **`README.md` Option Description**: `README.md` said the options "include `Auto`, `4G Only`, `5G Only`, `4G/3G/2G Auto`, etc." — a list matching neither the router nor the select. It now says the options are read from the router, gives the reference device's three, and explains the `Unknown (nn)` form.

### Notes

- **`08` = 5G Only is inference, and the record should say so.** `AccessList` publishes codes without names. The identification rests on three agreeing facts: the web interface offers exactly three modes, the router accepts exactly three codes, and `00`/`03` were already known. The code list is authoritative; the name is not.
- **Suite Status**: Suite **812 → 816**, ruff and mypy clean. Four new tests: the router's bands are sent back, the fallback when they cannot be read, options derived from `AccessList`, and the `Unknown (nn)` round trip.

## [1.2.0-dev42] - 2026-08-16 - Controls: Network Mode Write Confirmation and Settling Readbacks

### Summary

Handled transient `-1: Unknown` response on network mode changes via settling readback verification.

The attended hardware tier was run against the live router by the owner — every scripted write passed except `clear_traffic_statistics`, which was deliberately not run. It found one real defect, and three defects in the script itself. **This is the case the script exists for: nothing in the unit suite could have found it, because the router's own answer is the thing that was wrong.**

### Fixed

- **Changing the network mode reported an error for a change that worked.** The router applies the new mode, begins re-registering the radio, and answers the POST with `-1: Unknown` while doing so. `set_net_mode` treated that as a refusal and raised, so `async_select_option` raised, so Home Assistant showed an error — confirmed by the owner both from the script and from the HA UI, with the router's own web interface showing the new mode immediately afterwards. **The fact was already documented in the right place and the wrong conclusion drawn from it**: the `no_confirmation` reason on the select said a read-back would report a refused write, which is true of an *immediate* read-back and false after the radio settles. `-1` is now treated as **applied, response unverifiable** — settle for `NET_MODE_SETTLE`, re-read `net_mode`, and let that decide. A genuine refusal also answers `-1`, and the read-back is the only thing that separates the two.
- **`net_mode` added to `READ_BACK_ENDPOINTS`; `no_confirmation` removed from the network-mode select.** Three tests asserted the old belief structurally — that no reader may exist for a connection-affecting write — and are updated with the distinction that removed it: where the resulting state is readable once things settle, wait and read. Reconnect stays excluded, because nothing it reports afterwards separates a dial that worked from one that did not.
- **The guest-WiFi check tested nothing when the radio was off.** The guest SSID is gated by the radio, and the radio is normally off on the reference unit — so the usual case, not an edge one. The check now reads `WifiStatus` first and skips loudly with the reason.
- **`set_net_mode` wrote the mode the router was already in.** It targeted `00` unconditionally, so on a router already set to Auto it proved nothing either way — and produced the `-1` that started this. It now targets a mode that differs from current.
- **`send_sms` and `delete_sms` were never exercised.** Both were classified ATTENDED and excluded from the script on the grounds that each needs a target typed at a prompt, where a mistyped number reaches a stranger and a mistyped index destroys the wrong message. **That reasoning was about asking for a target, not about the writes.** The paired check does not ask: the message goes to the SIM's own `Msisdn`, read from the router, and the delete targets only the index that check created. Neither is offered alone — a send without a delete leaves litter, a delete without a send has nothing safe to remove. The possible operator charge is stated in the prompt.

### Notes

- **Nine of the ten writes are now verified against real hardware.** `clear_traffic_statistics` is the exception, by the owner's choice — it is irreversible and puts a step change into long-term statistics.
- **SMS Scripting Classification**: `scripts/write_classification.py` and the script's module docstring both carried the "deliberately unscripted" reasoning for SMS; both now record why it no longer holds.
- **Suite Status**: Suite **812 passing**, ruff and mypy clean.

## [1.2.0-dev40] - 2026-08-16 - CI and Workflows: Shared CI Workflow Bump

### Summary

Bumped shared GitHub Actions validation workflow to v2.0.12.

### Bumps

- **Shared CI**: Bump `.github` Shared CI Validation via SHA from v2.0.10 to v2.0.12

## [1.2.0-dev39] - 2026-08-16 - Documentation: Entity Note Hyphenation Fixes

### Summary

Fixed word wrapping and hyphenation defects in entity attribute descriptions.

Second `about_notes_review` run, against the notes as corrected at `[1.2.0-dev38]`. Report at `.notes/sensors_states/about_notes_review_20260816_2204.md`. 156 clean, 4 flagged, all valid.

### Fixed

- **Four hyphenated words shipped with a space in them** — `re- homes`, `Multi- carrier`, `half- parsed`, `per- location` — on the Reconnect button, LTE Transmit Power and Unread Msg. Each came from a line continuation ending `"...re- "`, so the space is in the concatenated runtime string and the user sees it in the entity dialog. Fixed by moving the line break, not by rewording. **A source grep cannot find these**: the broken text never appears on one line, which is why two prior sweeps missed them and why the review had to read the assembled note rather than the literal.
- **`unrecognised` on Antenna 1** (`sensor.py`), missed by the previous pass because it was not among the twelve words that sweep searched for.
- **UK spelling in two `diagnostics.py` comments** (`neighbours`, `neighbour`), reported as an out-of-scope observation rather than a finding, and fixed here.

### Notes

- **Suite Status**: `tests/test_entity_hygiene.py` 29 passing; ruff check and format clean.

## [1.2.0-dev38] - 2026-08-16 - Documentation: Entity Descriptions and Spelling Review

### Summary

Reviewed operational descriptions across all 160 entities and applied US English spelling standardization.

`about_notes_review` run across all 160 entity notes. Report at `.notes/sensors_states/about_notes_review_20260816_2129.md`. 139 clean, 21 flagged.

### Fixed

- **17 UK spellings in shipped `about` text**, applied as surgical single-word swaps with the surrounding sentences untouched: `initialise`, `signalling`, `stabilise`, `dialling`, `customisation`, `favour`, `tunnelling`, `Centre`, `judgement`, `neighbouring`, `summarised`, `licence`. Swept repo-wide in the same commit, so `__init__.py`, `all_sensors.md`, `test_unique_id_migration.py` and this file's own history are included.
- **Three notes carried developer narrative rather than user text.** `poor_signal` ended by telling the reader which assumption to revisit; `speed_limited` repeated it; the WiFi switch recounted that an earlier implementation "appeared to work and did not". The domain facts are kept — `poor_signal` and `speed_limited` now say the router does not publish the threshold, which is true and useful, rather than asserting one; the WiFi switch keeps the radio-versus-SSID distinction, which explains observable behavior, without naming bands the code does not distinguish.
- **`cleanup_unused_entities` did not state the limitation that actually bounds it.** It described removing entities for clients the router no longer reports without saying that the router retains away clients for months, so a user with a crowded Clients device could reasonably read the button as broken. Now says so, and both safety properties survive the rewrite: the no-preview warning and the guarantee that nothing is removed while the router has not answered. The same limitation was added to `README.md`.
- **`integration_health` trimmed** from 67 words by removing an editorializing close and a maintainer aside. The five attribute names stay — they are a published cross-project contract — as does the never-unavailable guarantee.

### Notes

- **Roughly 20 further notes exceed the length register and were deliberately left.** In each case the length is domain fact rather than padding: `rsrp` carries its own good/bad thresholds and its guard-band rejection behavior, `clear_traffic` carries irreversibility, `projected_usage` explains why it has no state class. Cutting them to length would have breached the prompt's fact-invariance rules. Enforcing the register literally is a separate decision about what gets sacrificed.
- **`[MISSING]` produced nothing actionable.** `nr_rsrp`, `nr_rsrq` and `nr_sinr` carry no numeric thresholds of their own but each refers to its LTE twin, which does. Adding NR-specific figures would have meant inventing them.
- **Entity Hygiene Reconciliation**: `tests/test_entity_hygiene.py` — 29 passing. That is the two-way reconciliation between `docs/about_attribute_list.md` and the descriptions, so doc and code are confirmed in step.
- **Upstream Standards Guidance**: The shared prompt, `dev_standards` §14 and `doc_style.md` were all changed by what this run exposed — principally a contradiction between §14 asking for a one-line note and requiring good/fair/poor guidance in the same sentence. Those changes are outside this repository.

## [1.2.0-dev37] - 2026-08-16 - Roadmap and Documentation: Feature Scoping and Cleanup Limitations

### Summary

Refocused roadmap strictly on user-facing features and documented hardware client retention constraints.

### Changed

- **`docs/ROADMAP.md` is features only**, and four entries were removed as chores: mutation testing (complete), the `manifest.json` version convention (no convention needed — the manifest is pegged to the working version with no dev tracking), the `FREQUENCY` unit selector (fixed at `[1.1.3-dev14]`, recorded here) and a declined SMS-webhook idea. A **Done** group is restored as the first group, holding the one roadmap item that shipped. **To Be Done** is omitted, having no members.
- **Three feature entries added** from `.notes/todo.md`: a new-device alert, retiring long-unseen device trackers, and separate 2.4GHz/5GHz WiFi switches. The first two share a persistence requirement and are marked to be designed together.

### Added

- **`README.md`**: the cleanup action cannot remove clients the router still lists, and Huawei routers retain away devices for months — they must be deleted in the router's own web interface.

## [1.2.0-dev36] - 2026-08-16 - Documentation: API Access Reference and ODM Metadata Warnings

### Summary

Corrected authentication requirement records in access documentation and noted ODM vendor naming traps.

### Fixed

- **`docs/huawei_how_to_access.md` claimed the integration ran an anonymous session**, and that "anonymous is enough for everything the integration polls". Both were wrong. `device.information` — the `CRITICAL_ENDPOINT`, whose failure aborts the whole fetch — returns **`100003: No rights`** without credentials, verified as a sole call on a fresh connection so it is not the bulk-sweep artefact the same document warns about. The config entry stores an empty username with a real password and the library authenticates on the password alone. **Clearing the password breaks the integration outright**, which the document previously implied was safe. The "one login, no elevated `admin` tier" finding is unchanged and still correct.
- **Recorded that `device.vendorname` is a trap.** It answers `{"version_name": "ZOWEE"}` — the ODM, not the brand — so adopting it as the device-registry `manufacturer` would relabel a Huawei-badged router with a name its owner has never seen. No brand field exists anywhere on this hardware: `device.basic_information` gives only `classify`/`devicename`, and `system.deviceinfoex` carries `devcap.Vendor` as an empty string. The hardcoded `"Huawei"` is deliberate and now documented as such.
- **Endpoint Status Review**: `system.deviceinfoex`, `device.basic_information` and `device.vendorname` moved out of "readable, never reviewed" — they have now been reviewed, with reasons, so the next person does not re-run the probe.

## [1.2.0-dev35] - 2026-08-16 - Documentation: Signal Analysis, Automations, and Monitoring Guide

### Summary

Added operational signal analysis guides, eleven worked automation blueprints, and configuration tailoring documentation.

### Added

- **Reading Your Signal Data** — which two numbers to start with, what they mean, how to establish a baseline, how to compare over time without writing code, and why there is no single overall-quality figure. Plus an explanation of the usage projection.
- **Tailoring What's Monitored**, and eleven worked automations: data-usage and projected-overage alerts, signal quality, cell-tower change, integration health, router reboot, auto-reconnect on a prolonged outage, polling auto-resume, a dynamic polling schedule and a morning status report.
- **Signal Analysis Chart**: Signal chart image at `.github/images/huawei_5g_snr_rsrp.png`.

## [1.2.0-dev34] - 2026-08-16 - Documentation: Entity Reference and 1.2.0 Release Notes

### Summary

Documented entity inventory, sub-device control groups, and SMS actions in README and draft release notes.

### Added

- **What You Get**, including how to read the `about` attribute and which entities enter long-term statistics; **Controls & Settings** split by sub-device; and every SMS action documented with parameters — `send_sms`, `delete_sms`, `delete_all_sms`, `get_sms_list`, `cleanup_unused_entities` and the `huawei_router_5g_sms_received` event.
- **`CHANGELOG.md`**: user-facing `[1.2.0]` release notes.

## [1.2.0-dev33] - 2026-08-16 - Documentation: Hardware Compatibility and Integration Comparison

### Summary

Added tested hardware compatibility list and architectural comparison against alternative integrations.

### Added

- **Compatibility & Tested Devices** — the tested H165-383 and its firmware, the expected-compatible Huawei, Brovi and SoyeaLink families, and the router families that are **not** compatible, each pointing at the integration that does serve them.
- **Other Options**, comparing this integration with HA Core `huawei_lte` and `william-aqn/huawei_lte_extended`.

### Removed

- **Gitignore Comment Cleanup**: Two stale `.gitignore` comments describing a 2026-08-15 incident that no longer needs restating.

## [1.2.0-dev32] - 2026-08-16 - Diagnostic Health: Health Error Logging and Entity Reconciliations

### Summary

Promoted failed health computation diagnostics from debug to warning and reconciled sensor inventory documents.

Two shared prompts run against the live integration: `sensor_review` (SCOPE=Full, Via_HAB) and `masked_errors_check`. Reports at `.notes/sensors_states/ha_sensor_review_20260816_1437.md` and `.notes/issues/masked_errors/masked_errors_20260816_1525.md`.

### Fixed

- **A failed health computation reported the integration as healthy, at DEBUG level.** `update_health` caught any error from `_compute_health`, logged it at `_LOGGER.debug`, and then installed a **clean** snapshot — so a verdict that had stopped working reported "no problems" indefinitely, with the only trace at a level nobody runs. The wrapper is right and stays: a verdict that crashed the poll it diagnoses would be worse than no verdict. What was wrong is where the failure went. **This sensor exists to explain an outage, so the one state it must never report cleanly is its own failure.** The first failure per session now logs at WARNING and the snapshot carries `severity: warning` and `health_verdict_unavailable`; later failures stay at DEBUG, because a broken computation is broken on every poll and one warning per poll is how a warning stops being read. Found by `masked_errors_check` as its only actionable finding.
- **`docs/all_sensors.md` did not reconcile with the live integration** — the long-standing **P-5**, now with specifics. Two rows described sensors that exist nowhere in code or HA (`uplink_frequency`, `downlink_frequency`, the "(Secondary)" LTE frequency pair). The header claimed **166** static entities against **159**; the Signal, SMS and Clients section headings and summary rows were each wrong by a different amount; and `cleanup_unused_entities` was registered as an action but undocumented. Every section heading now reconciles against its own rows, verified programmatically rather than by eye.
- **`README.md` claimed "121+ entities"** against 159 static plus one tracker per client.

### Notes

- **Findings that were checked and turned out to be nothing**, recorded because a future run will otherwise re-derive them: the 38 apparent unit mismatches are all either native-versus-displayed units (`suggested_unit_of_measurement`) or an artefact of the WiFi and Clients tables having no Unit column; `value_min_max.md` reconciles exactly, 70 keys both directions; and all 162 live entities publish an `about` note.
- **The masked-errors audit found nothing in three of four classes, and that is the result rather than a failure to look.** Class B's required fix pattern is already implemented in both halves — a 100-second inactivity check before the request and expiry-code retry after it. Class C is covered by an assertion audit reporting 0 of 677. Class D's two `type: ignore` were verified by removing them and reading mypy's actual message; both are real and both carry accurate justifications in the allow-list.
- **One "obvious fix" was tried and rejected.** Importing `ScannerEntity` from `homeassistant.components.device_tracker.entity` removes the `attr-defined` error entirely — and would be backwards: HA deprecated that submodule path in 2026.6 with removal in 2027.6, and `DEVELOPMENT.md` records the fix as moving *to* the top-level import. The suppression covers a re-export gap, not a missing attribute.
- **Suite Status**: Suite **812 passing**, 100% line and branch coverage. Both shared prompts were updated from what the runs exposed; those changes are outside this repository.

## [1.2.0-dev31] - 2026-08-15 - Test Suite: Mutation Testing Triage and SMS Parser Fixes

### Summary

Killed 1400 mutants in mutation test runs, fixed empty SMS index handling, and enforced write-confirmation exclusions.

Two runs and a triage — the documented cadence. **1633 mutants; survivors 356 → 231, killed 1277 → 1400**, zero timeouts. `coordinator.py` alone went 237 → 126. Suite **730 → 810**, 100% line and branch throughout.

### Fixed

- **`parse_sms_list` lost the entire inbox on one malformed message.** The comprehension admits any message whose `Index` **key** is present, and an empty `<Index/>` element arrives as `None`. A `.get` default only applies to a *missing* key, so `int(None)` raised `TypeError` — and because the raise happens inside the comprehension, one bad message discarded every other message with it. Fixed with `int(msg.get("Index") or 0)`. Found by a test written against a surviving mutant.

### Added

- **80 tests**, each written against a specific survivor. The largest groups: coordinator construction and its six `contextlib.suppress` latch-restore blocks (88 survivors — every prior test supplied *valid* stored data, so the handler was never entered and narrowing what it suppressed changed nothing observable); the poll path's `update_health` flags, repair-issue arguments and strike boundary (~69); and the `parse_sms_list`, `_current_apn_profile` and `_parse_nr_band_from_band` value paths.
- **`no_confirmation` on the button, select and switch entity descriptions** — Section 22's requirement that a write-confirmation exclusion be *declared on the entity*, not left as an unwritten rule two modules away. Network Mode and Reconnect carry it with their reason. Four sweeps hold it, including one asserting the declaration and the structural protection cannot drift apart. **§22 moves to DONE.**

### Changed

- **`build_device_info`'s label map is hoisted to `SUB_DEVICE_LABELS`** and reconciled in both directions against the groups the descriptions actually use. Its `group.capitalize()` fallback produces **the identical string** for `system`, `signal`, `data` and `clients`, so a mistyped key there is invisible to every behavioral test — four mutations of it survive by construction. The fallback is kept deliberately: a `KeyError` would fail entity setup over a typo, which is worse than a slightly wrong label. Verified by introducing a typo and watching the new check fail.

### Notes

- **The parked P-10 decision was based on a false premise and is withdrawn, not deferred.** `sensor.py` was expected to produce over a thousand survivors of `about`-note text, forcing a choice between moving the notes to their own module and a project-scoped `do_not_mutate_patterns`. It produced **53, and not one is a note**: `mutmut` mutates function bodies, and the notes live in a module-level tuple. Nothing needs moving.
- **The 231 remaining survivors are triaged, not unknown**, and are predominantly equivalent mutants — falsy-default swaps, `cast()` annotation strings with no runtime effect, and the four `SUB_DEVICE_LABELS` keys above. The cadence is two runs and chasing a mutation score is explicitly warned against, so this is the end state.
- **A triage error, recorded rather than smoothed over.** The first `helpers.py` / `sensor.py` batch killed 9 mutants against `coordinator.py`'s 111, because those tests were aimed at mutants that cannot be killed — classified from the *shape* of the diff instead of from what the mutation would actually produce. A third batch closed the genuinely killable remainder in `device_tracker`, `_tracked_macs` and `build_device_info`.

## [1.2.0-dev30] - 2026-08-15 - Verification Pass: Live Readback Validation and Timer Callback Tests

### Summary

Validated live readbacks against hardware and added tests executing scheduled follow-up refresh timer callbacks.

A pass over work that had been **verified and then invalidated by later changes**, rather than over claims made without checking. Three of the items turned out to be assertions that were wrong rather than defects, and those are recorded as such.

### Fixed

- **The follow-up refresh timers were never actually fired by any test.** Every case around `async_schedule_refresh` patched `async_call_later` and asserted it had been *called* with the right delay. None ran the scheduled callback, so the mechanism could have scheduled a function that did nothing and the suite would have stayed green — and with polling paused that refresh is the only way a user ever sees the result of the button they pushed. Two tests added: one fires the callback and asserts the refresh happens, one asserts the pending handle is cleared so unload cannot invoke a spent cancel.
- **`docs/huawei_how_to_access.md` had three stale claims.** "Fifteen read endpoints per cycle" — there are **26**; "Eight writes" — there are **ten**; and eight endpoints listed under *readable, not polled* had been adopted in `[1.2.0-dev11]`. Corrected, and the survey section reframed as the record of a decision rather than a statement of current state.
- **`AGENTS.md`'s sweep table was missing eleven entries** — every sweep added this session plus the whole write-classification family. 20 rows → 31.

### Added

- **`check_read_back_endpoints` in `scripts/hardware_check.py`**, safe tier, read-only. The Section 22 confirmation compares one key out of one endpoint, and every unit test supplies that block itself — so the suite proves the comparison logic and nothing about whether the router answers in that shape. A wrong key would make every write report *unverified* for ever, silently. **Run against the live router: all three pass** — `dataswitch`, `WifiStatus`, and the nested guest `WifiEnable`.
- **Three success patterns in `docs/DEVELOPMENT.md`** — the radio-level master WiFi switch, the Section 22 write confirmation and its three outcomes, and the Section 9 options reload with its live-key allow-list.

### Notes

- **Three earlier claims of "unverified" were themselves wrong**, and checking cost less than the claims did. The read-back calls **are** covered by `test_library_contract.py`, which extracts calls by regex over `api.py` — proven by renaming `mobile_dataswitch` and watching the sweep fail. The tracker `unique_id` migration **is** tested against a real entity registry, asserting the row is rewritten in place. And `also_copy` refreshing a stale mutant artefact is now confirmed end to end, not just at the config layer.
- **Two `dev_std_review` conformance cells were wrong and are corrected to PARTIAL.** §22, because no entity description declares the read-back exclusion the section asks for — it is enforced by the absence of a reader plus a test, which is enforcement rather than declaration. §9, because it is covered only against mocks and the live check is unresolved. Both were first recorded DONE in the same pass that wrote the code they assess.
- **Suite Status**: Suite **728 → 730**, 100% line and branch coverage.

## [1.2.0-dev29] - 2026-08-15 - Tooling: Ruff Version Bump

### Summary

Bumped Ruff linter dependency.

### Bumps

- **Validate Bump**: Update `ruff` from 0.16.1 to 0.16.2

## [1.2.0-dev28] - 2026-08-15 - Sensor Configuration: Per-Entry Projection Caching and Source Root Resolvers

### Summary

Scoped projection memoization cache per config entry and fixed source root resolution during mutation runs.

### Fixed

- **The projection memo was module-level and shared by every config entry.** Introduced in `[1.2.0-dev23]` to stop the projection being computed twice per state write, it held a single slot for the whole component — so with two routers configured each poll replaced the other's entry and the memo never hit. It degraded to no memo at all, silently, on exactly the installs that poll most, and it also persisted between tests. Moved to `coordinator.projection_cache`, where it is naturally per entry and dies with the entry, alongside `reload_signature` which is there for the same reason.
- **The Section 12 translation checks read mutated source.** They grep `translation_key="..."` out of `.py` files resolved from the imported package, which points into `mutants/` during a mutation run. mutmut mutates **function bodies**, and `coordinator.py:382` and `:398` use `translation_key=` inside the function that raises a repair issue — so the checks collected `XXauth_failedXX` and `AUTH_FAILED` and correctly reported that they do not resolve, failing clean-test collection and aborting the run before a single mutant was tested. `_component_root()` now resolves through `_shipped_root()` and reads what ships. **Literals in module-level constants are never mutated**, which is why `zte_router_5g` runs the same check over a `sensor.py` holding 75 `translation_key` literals and is unaffected — all 75 are in a module-level tuple.

### Added

- **Two tests for the `write_not_confirmed` placeholder.** The message text and the `translation_placeholders` dict were written separately and nothing brought them together; a mismatch is invisible in review and at runtime to everyone except the user, who sees a raw `{action}`. The first renders the shipped message and asserts both that the substitution happened and that no unfilled placeholder survives, in both translation files. The second reads the raise site and asserts the supplied names match the message's. Neither closes the loop alone.

### Notes

- **Projection Cache Helper**: A `value_fn` receives only the payload and cannot reach the coordinator, so `native_value` now reads the memoised projection directly — joining the two keys it already special-cases. `_projected_bytes` remains the description's `value_fn`, uncached, so the description sweeps still see one and the calculation stays testable from a bare payload. Four `test_projection.py` cases repointed to `_compute_projection`, which is what they were testing.
- **Suite Status**: Suite **726 → 728**, 100% line and branch coverage, 0 partial branches. `ruff` and `mypy custom_components/ --strict` clean.
- **The Section 9 reload was verified live on 2026-08-15** and the `dev_standards` cell is now DONE. Renaming the entry through Configure renamed the entry **and all six sub-devices** and triggered a fetch — both are the reload seen from its effects, since sub-device names are written into the registry from `entry.title` at setup and only a rebuild rewrites them. Entity names correctly did not change. **An earlier attempt on the same build showed the title changing alone**; the probable cause is that the running Home Assistant still held the code loaded before the listener existed, which is plausible rather than confirmed and cannot be established after the fact.

## [1.2.0-dev27] - 2026-08-15 - Dependencies: URL Normalization Dependency Removal

### Summary

Removed unused url-normalize dependency in favor of native in-tree URL cleaning routines.

### Removed

- **`url-normalize==3.0.0`** from `.validate/requirements_custom.txt` and, through the sync, `requirements_test.txt`. Nothing imported it. `api.py`'s `_normalize_router_url` and `config_flow.py`'s `_clean_host` do the work in-tree — bare IPs, missing or uppercase scheme, trailing slashes — and `api.py` records why: the `url_normalize` / `idna` stack was avoided deliberately to remove a UTS46 import race during HA startup. `manifest.json` never listed it, so users were never installing it, and `huawei-lte-api` does not require it (`pycryptodomex`, `requests`, `xmltodict`). `zte_router_5g` and `unifi_network_monitor` carry no reference to it either.

### Changed

- **Manifest Version Tag**: `manifest.json` reformatted. **Its `version` still reads `1.2.0-dev25`** and does not match this commit's tag.

### Notes

- **Tagging History**: A spelling and formatting pass over `requirements_test.txt`, `docs/huawei_how_to_access.md` and three test files was committed separately as `e38709e`, **tagged `[1.2.0-dev24]` in error** — that tag already belonged to `a24a38a`. `dev26` is unused.

## [1.2.0-dev25] - 2026-08-15 - Test Infrastructure: Entity Hygiene Sweeps and Unverified Write Refresh

### Summary

Tightened entity count thresholds in attribute sweeps and removed redundant full refreshes on unverified writes.

### Fixed

- **The Section 14 runtime sweep's floor was 20 against an actual 161.** `test_no_live_entity_publishes_a_recorded_attribute` asserts how many entities it inspected so it cannot pass over an empty set. The figure was a guess made when the test was written; measured afterwards it is 161, so the sweep would have reported success with seven eighths of the component silently dropping out. Raised to 150, with the measured number recorded beside it.
- **The Section 12 icon check accepted `_attr_icon` as satisfying it.** Any entity setting an icon in code passed without an `icons.json` entry — which is the hole, not an exemption: §12 wants icons in `icons.json` where they are translatable and reviewable in one place. Now only an `icons.json` entry or a `device_class` counts.
- **An unverified write forced a full refresh.** The Section 22 read-back's third outcome — the write succeeded, the confirming read did not answer — ended in `async_force_refresh()`, so a transient blip cost two reads **and** all 26 endpoints. That is more work than the debounced refresh the read-back replaced, and it lands precisely when the router is already struggling. Removed; the next scheduled poll settles it. Both tests now assert the refresh is **not** awaited, which is the load-bearing assertion in each.

### Changed

- **Mutation Scope Addition**: `sensor.py` added to `.validate/mutmut_modules.txt`. It is the project's highest-value module for mutation — every guard band and every `value_fn` — and was the only omission among the three projects that run mutation testing.

### Notes

- **Suite Status**: Suite **726 passing**, 100% line and branch coverage, 0 partial branches. Coverage held without new tests: the removed branch took its own partial with it.
- **A third behavior change was added to the `[1.2.0-dev23]` entry rather than left unstated** — a *refused* write now takes about two seconds to report, because `READ_BACK_RETRY_DELAY` is 1.0s and the read-back tries twice. A confirmed write is a single read and remains faster than what it replaced.

## [1.2.0-dev24] - 2026-08-15 - Test Quality: Regression Proofs for Rounding and Translation Sweeps

### Summary

Verified rounding and per-platform translation resolution tests against real injected regressions.

`dev_standards` §11 requires that a test claimed against a `**Test:**` tag has been **shown to fail** when the thing it guards is broken. Verifying the tests added in `[1.2.0-dev23]` changed two of the claims.

### Added

- **Rounding tests for §6.** `[1.2.0-dev23]` added rounding to `parse_signal_value` with no test covering it, so the tag could not honestly be claimed. Four tests: the rounding itself, that it reaches `_safe_float` (a refactor giving the wrapper its own conversion would leave the entities unrounded while the parse test still passed), that the None/empty/garbage guards are unweakened, and that whole numbers are untouched.
- **§12's checks rewritten against LIVE entities.** The first version read source with a regex over `translation_key="..."`. The tag specifies *live entities*, and the difference is not cosmetic: source-reading cannot tell which platform an entity actually landed on. Both checks now iterate constructed entities and resolve **per platform**.

### Notes

- **Verification, and what it changed.** For §14 the first attempted regression — dropping `about` from a subclass's `_unrecorded_attributes` — was caught by the **existing static sweep as well**, so it proved nothing about the new test. Breaking it the way the section actually describes did: an attribute key added inside the projection's `extra_state_attributes`, which is built by a function on the description. **Static passed; the runtime sweep failed.** For §12, a live key was filed under the wrong platform in `strings.json` — the source-reading check passed and the live check failed, which is why that test was rewritten rather than recorded as a partial.
- **Regression Protocol**: Every regression was applied to a byte copy and restored with an `md5sum` comparison, per `agent_conventions.md` §2. Nothing was restored from git.
- **Suite Status**: Suite **720 → 726**, 100% line and branch coverage, 0 partial branches.

## [1.2.0-dev23] - 2026-08-15 - Options Flow: Live Updates, Write Confirmations, and Cleanup Button

### Summary

Added config options update listeners, targeted single-endpoint write confirmations, and client tracker cleanup button.

Closes every finding from `dev_std_review` and `code_review` that the owner accepted, in one pass. §3 (`format_mac()`) was **explicitly declined** — see Notes.

### Fixed

- **An Options-flow change to the host, username or password never reached the running integration** (`dev_standards` §9; `dev_std_review` finding 1.1; `code_review` Medium; `status_plan.md` P-9). `async_setup_entry` handed all three values to `HuaweiRouter5GAPI` once at setup and **no `add_update_listener` existed anywhere in the component**, so a user who changed the router's password watched the Options form validate — `_validate_credentials` really does log in — and then saw nothing change until a restart or a manual reload. **The inconsistency was the sharp part: Reauth reloads and Reconfigure reloads; Options edits the same three fields and did not.** Fixed with an update listener and a `LIVE_OPTION_KEYS` allow-list holding `scan_interval` and `stop_polling`, both of which are read fresh every cycle and are correctly live. Ported from `zte_router_5g`, including its `reload_signature` — comparing signatures is what keeps a nudge of the polling slider from tearing down the router session.
- **Numeric values were not rounded at parse time** (§6). `parse_signal_value` returned `float(s)` unrounded, and it is the single point every numeric value in the component passes through. With 27 entities setting `suggested_display_precision`, the dashboard hid the excess while the **unrounded** value reached the recorder and long-term statistics — so the stored history carried precision the screen never showed and nothing ever looked wrong.
- **Writes were confirmed by a debounced full refresh rather than by reading the device** (§22). Every write path ended in `async_force_refresh()`, which is subject to HA's 10-second debounce and fetches all 26 endpoints to learn one flag — during which the frontend's optimistic toggle reverts and then corrects itself. Replaced with a targeted single-endpoint read-back keeping §22's **three outcomes distinct**: agrees → publish immediately; disagrees twice → raise a translated error; **read failed or omitted the key → unverified, not failed**. That third row is the point of the mechanism, and collapsing it into failure is what reports a working command as broken on every transient blip.
- **The projection was computed twice on every state write** (`code_review` Medium). `_projected_bytes` and `extra_state_attributes` each called `_projection` to produce two halves of one answer. Memoised on the coordinator payload by identity.

### Added

- **Clean up unused entities** — a button on the **Clients** sub-device, the same work as the `cleanup_unused_entities` action reached without writing a service call, as `unifi_network_monitor` does. **Two deliberate differences from the action.** The action loops every config entry, which is right for a service; a button belongs to one entry and cleans only that one — with two routers, reusing the action's loop would mean pressing the button on one router silently removed trackers on the other, invisible with a single router and therefore exactly the kind of thing that ships unnoticed. And there is no `dry_run`: a button takes no arguments, so it is the commit step and the note points at the action for the preview. Placed on Clients rather than System, unlike UniFi's, because every entity it can remove lives there.
- **Section 12's translation-resolution check, which did not exist** (`dev_std_review` finding 2.2). Both directions, compared against the **code** rather than file-to-file — a matching entry count between `strings.json` and `en.json` says nothing, since both can carry the same stale entry and both can miss the same live entity. The only thing that had ever compared these was `iqs_next_steps` Check B, an analysis pass run by hand, and when it ran on 2026-08-14 it found two dead entity strings orphaned since 2026-05-02.
- **Section 14's runtime attribute sweep** (`dev_std_review` finding 2.3), in `tests/test_recorder_runtime.py`. The existing static sweep stays; the standard requires the runtime form because description-driven entities build attributes from a function on the description, where no static check can see the keys — and this component is exactly that shape. Forces disabled-by-default entities on, since the identity sensors ship disabled and are the most likely to publish something nobody re-checked.
- **Exceptions Block Definition**: `exceptions` blocks in `strings.json` and `translations/en.json` for the new `write_not_confirmed` error.

### Notes

- **§3 (`format_mac()`) was declined by the owner, and the reasoning is recorded rather than the fix.** The standard does mandate it (`dev_standards.md:77`). This project canonicalizes to its own form — lowercase, colons stripped — consistently at the config flow, and that value is `entry.unique_id`, every sub-device identifier and every entity `unique_id`. Adopting `format_mac()` would change all of them, orphaning 166 entities and losing their history, in exchange for comparability with a hypothetical native integration claiming the same MAC. **`zte_router_5g` is not a counter-example**: it keys on IMEI and never touches a MAC, so §3's bullet never fires there. The two projects hit different branches of the same rule.
- **§11 is not yet DONE**, and adding `sensor.py` to the mutation list is what closes it. Both siblings mutate `sensor.py`; Huawei is the only one that does not, because `[1.2.0-dev18]`'s 158 `about` notes generate over a thousand string-literal mutants. Carried as item 6 in `status_plan.md` with `coordinator.py`'s unrun mutants (P-11).
- **The read-back map is an explicit allow-list**, so a write path cannot reach an arbitrary part of the router. Network mode and Reconnect have no reader by design — both re-establish the connection, so the router answers abnormally *while succeeding* and a read-back would report a working command as failed. §22 asks for that exclusion to be visible in review rather than left as an unwritten rule; a test asserts no reader exists for either.
- **Three behavior changes worth knowing about.** An Options edit now reloads the entry, which it never did. A write whose confirmation cannot be read no longer raises — it previously did, because the confirmation was a coordinator refresh whose exception propagated; under §22 that outcome is *unverified* and is left to the next poll. And **a refused write now takes about two seconds to report the refusal** — `READ_BACK_RETRY_DELAY` is 1.0s and the read-back tries twice, because these routers commonly answer the first read after a write with the old value. A *confirmed* write is a single read and is faster than the debounced refresh it replaced.
- **Helper Functions Relocation**: `_stale_tracker_entities` and `_tracked_macs` moved from `__init__.py` to `helpers.py`. They now have two callers, and a platform module importing from the package `__init__` would be a circular import.
- **Suite Status**: Suite **683 → 720**, 100% line and branch coverage, 0 partial branches. `ruff`, `mypy custom_components/ --strict`, IQS static all clean.

## [1.2.0-dev22] - 2026-08-15 - Code Quality: Code Review Findings and Action Label Precision

### Fixed

- **A shipped `about` note named an action by a label the UI does not use.** The device-tracker note said "use the Cleanup Unused Entities action"; the action's display name is **"Clean up unused entities"**, so a user searching the action picker for "Cleanup" finds nothing. `dev_standards` §14 requires these strings to be written for the user, and one wrong word is what makes a reader distrust the rest of the note.

### Notes

- **Code Review Verdict**: `code_review` ran with `SINCE=f5ae452` — the baseline this work started from — and reports **0 Critical, 0 High, 2 Medium, 1 Low**. Report at `.notes/code_review/code_review_20260815_0756.md`. It is deliberately the last pass of the sequence, after the mutation run and both depth reviews, and a thin result is the expected outcome rather than a failure to look.
- **The dominant theme is absence rather than error.** Neither Medium finding is wrong code; both are a missing connection. The projection is derived independently by `native_value` and by `extra_state_attributes` — they cannot disagree today, and nothing structural keeps it that way. And an Options-flow change to host, username or password never reaches the running integration, because there is no update listener and no reload: Reauth and Reconfigure both reload, Options edits the same three fields and does not.
- **The Options-flow gap is left for its own commit.** It is a user-visible behavior change — an options edit would start reloading the entry — and it was raised independently by `dev_std_review` earlier in this run. It is recorded as `status_plan.md` §P-9 and in the review, from two directions, rather than folded into a review commit.
- **Masked Errors Check**: Masked-errors companion check clean on all three classes. The single Class C finding of this run — `assert_links_to_parent()` asserting only that `via_device_id` was truthy — was fixed in `[1.2.0-dev20]`.
- **Suite Status**: Suite unchanged at **683 passing**, 100% line and branch coverage, 0 partial branches, ruff and `mypy --strict` clean, IQS static PASSED.

---

## [1.2.0-dev21] - 2026-08-15 - Depth Review: SMS Deduplication and Event Payload Contracts

### Summary

Added repeated-poll unit tests verifying SMS deduplication and asserted complete event payload schemas.

### Added

- **A repeated-poll test for `_check_new_sms`.** The steady state of this integration is the **same message list, poll after poll**, and every existing test called it exactly once — so the de-duplication was only ever observed as "the first call did the right thing". The regression that misses is one character: `>` becoming `>=` at the timestamp comparison re-qualifies every message at the latest timestamp on every poll, firing a duplicate `huawei_router_5g_sms_received` event forever, with the whole suite green. The new test polls three times: baseline, unchanged, then one genuinely new message — the third call is what separates working de-duplication from de-duplication that has stopped firing anything at all.
- **The full event payload is now asserted.** `entry_id`, `phone` and `date` were never checked. The payload is a published contract — documented in three places in `README.md` and used as an automation trigger — and `entry_id` is what a multi-router user filters on to tell which router a message arrived at. Values differ per message so a swap between the two events cannot pass.

### Notes

- **Level 1 Review Findings**: `testing_deeper_lev1_review` produced **two** findings and that is the right answer. Most candidates dissolved on inspection: the strike budget is already driven to its limit and past it, the auth retry-once path is covered in `test_reliability_ext.py`, both session-expiry codes are parametrized, and paused-on-the-very-first-poll — the permutation most likely to be missed — was already covered. Both surviving findings are in `coordinator.py`, the one module in the mutation scope that produced no verdicts, so nothing mechanical was ever going to find them.
- **Review Artifact Appending**: The review's findings are appended to the same `recommendations_20260815.md` the mutation pass wrote, as Part 2. Overwriting would have destroyed the mutation record and a new filename would have been invisible to `testing_deeper_lev1_implement`, which resolves the path from a date alone.
- **Suite 682 → 683**, 100% line and branch coverage, 0 partial branches, assertion audit PASSED, ruff and `mypy --strict` clean.

---

## [1.2.0-dev20] - 2026-08-15 - Diagnostics and Data Sanitization: Diagnostic Tokens and Address Redaction

### Summary

Fixed firmware version redaction in diagnostic dumps and expanded unit tests for diagnostic tokenization.

### Fixed

- **The diagnostics sweep was rewriting the firmware version as an address.** `ConfigEntry.data` stores the version under `sw_version`; `NEVER_SWEPT_KEYS` listed only the router's own spelling, `SoftwareVersion`. A four-part version such as `11.0.1.1` matches the IPv4 shape exactly, so **every diagnostics download since the Phase 2a rewrite has published `ip-1` in its place**. `sw_version` and `hw_version` are now listed alongside the router's spellings. Section 20 requires the diagnostic substance to survive, and the firmware version is the first thing a maintainer reads.

  Found by a test written for a mutation finding, not by review. It is the **third** time on this module that a key was covered under one spelling and missed under another — the other two were `Spn` versus `spn` and `Mccmnc` versus `Numeric`, both found by the live-capture audit.

### Added

- **27 tests implementing the 13 findings** in `.notes/issues/testing_deeper/recommendations_20260815.md`. The largest group asserts what the diagnostics sanitizer **produces** rather than only what it removes: that identifiers are replaced by tokens rather than deleted, that the tokens carry their prefixes, and that two different inputs get two different tokens. Every previous assertion was negative, and deleting every address satisfies a negative assertion completely.
- **Cycle Bounds Edge Tests**: `cycle_bounds` is now tested with a deliberately awkward `now`, at the exact cycle boundary, and rolling backwards from January into December. The projection's blended rate is pinned to a hand-computed value rather than a range.
- **Device Info Parent Linkage**: `build_device_info` now has its parent link asserted at the call boundary, and its three hardware-identity fields asserted with distinct sentinels.
- **Parser Edge Cases & Sentinels**: `parse_sms_list` is tested with fields missing, with non-message entries, and at both edges of its metadata-offset heuristic; `parse_signal_value` with the `khz` and `ghz` suffixes; both complex parsers with the router's `""` / `N/A` / `--` sentinels.

### Notes

- **Correction to `[1.2.0-dev19]`.** That entry called the diagnostics finding "the backstop has never been driven by a MAC or an IPv4 address", on the assumption that `re.sub` raises when its replacement function returns `None`. **It does not** — it treats `None` as an empty replacement and deletes the match, so the backstop *is* reached and the mutants survived for a different reason: the tests could not tell tokenization from deletion. Verified by applying the mutation to a byte copy, running the suite against it (39 tests, all green) and restoring with a hash check. The finding is real and is fixed here; its mechanism and severity in that entry were wrong, and the report has been corrected in place.
- **Suite 655 → 682**, 100% line and branch coverage, 0 partial branches, assertion audit PASSED, ruff and `mypy --strict` clean, IQS static PASSED.

---

## [1.2.0-dev19] - 2026-08-15 - Test Infrastructure: Mutation Testing Setup and Test Root Resolvers

### Summary

Configured mutation testing framework and fixed test suite source path resolution when executing in mutant workspace trees.

### Added

- **`.validate/mutmut_modules.txt`** — the modules worth mutating, chosen by reading the tests rather than guessed: `helpers.py`, `diagnostics.py`, `device_tracker.py`, `coordinator.py`. Every exclusion carries its reason in the file. `coordinator.py` is a deliberate departure from `zte_router_5g`, which excludes it: the API is mocked here too, but the strike budget, the endpoint counters, the health snapshot and the SMS dedup are real code with real boundaries.
- **`setup.cfg`** — **generated** by `.workbench/sync_shared_files.sh` from the shared template plus the module list. Nothing in it was hand-edited; it is tracked here on the same basis as in `zte_router_5g`.

### Fixed

- **Three static checks were reading the wrong tree, and each stopped the mutation run before a single mutant was tested.** `mutmut` runs the suite from a `mutants/` copy holding only `custom_components/`, `tests/` and `also_copy` — so `docs/` is absent, and every mutated copy of a function carries its `# type: ignore` comment again. The two document reconciliations raised `FileNotFoundError`; the suppression sweep turned two reviewed suppressions into several hundred unreviewed ones. A `_shipped_root()` helper resolves from the first ancestor carrying a `docs/` directory, which steps out of the mutant tree. It never falls back to a copy and never skips — a genuinely missing tree still raises.

### Notes

- **A mutation run that tests nothing exits 0.** Both failed attempts reported success and generated 1258 mutants; the real message, `failed to collect stats. runner returned 1`, appears only if the output is read.
- **Do not run `mutmut` under a shell timeout.** A `SIGTERM` mid-write left one `.meta` file zero-length, which made the results store unreadable for every module. An interrupted run is safe by design; a killed one is not.
- **Result: 1258 mutants, 1048 tested over three modules, 134 survivors, 14 findings, none needing a source change.** The report is `.notes/issues/testing_deeper/recommendations_20260815.md`; equivalents are recorded separately so the next run does not re-derive them.
- **The finding that matters is in the diagnostics scrubber.** `_sweep` is the backstop for keys the module does not enumerate, and it has never been driven by a MAC or an IPv4 address — both substitutions can be replaced by a function returning `None`, which would raise on any match, with the suite green. The live-capture audit could not have found this: a capture exercises the key-specific branches, and `_sweep` is what catches everything else.
- **`coordinator.py` was generated but never tested**, and `sensor.py` is excluded because its 158 `about` notes would generate over a thousand string-literal mutants. Both are recorded as open items rather than quietly dropped.
- **Suite Status**: Suite unchanged at **655 passing**, 100% line and branch coverage, 0 partial branches, ruff and `mypy --strict` clean.

---

## [1.2.0-dev18] - 2026-08-15 - Entity Documentation: Explanatory About Attribute Notes on Every Entity

### Summary

Added static descriptive about notes to all 158 entity descriptions and implemented unrecorded attribute sweeps.

### Added

- **An `about` note on all 158 entity descriptions plus the device tracker.** A short, static attribute saying what the reading means and, where it matters, what it does not. Mechanism ported from `zte_router_5g`: an `about` field on each description, a `HuaweiAboutEntity` mixin in `helpers.py` that exposes it and lists it in `_unrecorded_attributes`, and `_with_about` for the entities that publish attributes of their own.
- **`docs/about_attribute_list.md`**, reconciled against the code in both directions by `test_about_attribute_list_doc_matches_the_code`. It compares the note **text**, not just the key set.
- **Five sweeps** so the set cannot decay: every description carries a note, the note is long enough to be a note, the device tracker's class-level note exists, `about` stays out of the recorder on every class that redeclares `_unrecorded_attributes`, and the note actually reaches the attribute dict on an entity that overrides `extra_state_attributes`.

### Fixed

- **Projected Usage never published its `confidence` attribute.** `_Projection` has computed it since the sensor shipped and both `docs/all_sensors.md` and the README have described it, but nothing ever put it into `extra_state_attributes`. It now publishes `confidence`, `cycle_start`, `cycle_length_days`, `elapsed_days` and `basis`, all excluded from the recorder. An estimate with no way to weigh it is a number, not information.
- **`docs/all_sensors.md` had four tables broken by a stray blank line**, so 38 entity rows rendered as plain text rather than as table rows, and one WiFi row carried six cells in a five-column table. Found by `markdownlint`, which had not been run over the document since those rows were added.

### Notes

- **`_unrecorded_attributes` is not unioned across base classes.** Home Assistant resolves it by ordinary attribute lookup, so a subclass declaring its own set silently discards the mixin's `{"about"}`. Every declaration in the component now starts from the public `ABOUT_UNRECORDED`, and a sweep holds it — the failure is invisible in a diff of the subclass.
- **Note Length Enforcement**: The minimum note length is enforced deliberately. It caught nineteen notes on the first run that were restatements of the entity name; all nineteen were rewritten rather than the bar lowered.
- **Suite 644 → 655**, 100% line and branch coverage, 0 partial branches, assertion audit PASSED, ruff and `mypy --strict` clean, IQS static PASSED.

---

## [1.2.0-dev17] - 2026-08-15 - Diagnostics: Router Diagnostics Binary Sensor

### Summary

Added router diagnostics binary sensor surfacing router-reported connection health verdicts and error breakdown attributes.

### Added

- **Router Diagnostics** binary sensor, from `monitoring/onekey_diag` — the router's own verdict on its connection, with the reasons it gives as attributes.
- **Deliberately separate from Integration Health.** That sensor answers "is this integration working"; this one answers "does the router think its connection is working". They can legitimately disagree, and one green light meaning both would be worse than either.
- **Single Entity Synthesis**: One entity rather than ten: nine of the ten fields read `0` permanently on a healthy router.

### Notes

- **`connection_status` is a verdict, and `2` means healthy** — decoded by taking the data session down and reading the block in both states. Reading it as a boolean inverts the sensor completely.
- **Connection Status Heuristic**: The check is `!= "2"`, not `== "8"`. Only those two values have been observed, so treating not-known-good as a problem is sound while enumerating failure codes would be a guess.
- **Raw Diagnostic Payload**: The raw block is published alongside the labels, because seven of the nine reason labels are read from their field names rather than measured.

---

## [1.2.0-dev16] - 2026-08-15 - Controls and Sensors: Master WiFi Radio Switch and Voice Entities

### Summary

Added hardware master WiFi switch and voice status entities.

### Added

- **A master WiFi switch**, which an earlier attempt could not make work. There are two levels: the **radios** (`wlan/status-switch-settings`) and the per-SSID flags (`wlan/multi-basic-settings`). The SSID flags are gated by the radio, so writing them while the radio is off changes nothing — that is why the Guest switch works and a WiFi switch built the same way did not.
- **Format Error Workaround**: The library's own `wlan.wifi_network_switch()` answers `100005: Request format error` on this hardware. The write round-trips the endpoint's own GET response with `wifienable` flipped, the same pattern as `set_guest_wifi`. Verified both directions live.
- **Line State** sensor and **VoLTE** binary sensor. `voice.voicebusy()` returns `Idle` — live line state. An earlier pass reported no call state existed, which was wrong and came from a bulk sweep that had corrupted its own session.

### Fixed

- **Ten fetched blocks were missing from `ENDPOINT_NAMES`** — the eight added with §T-4 plus the two voice blocks. A block absent from that map cannot be reported as a degraded capability, so those endpoints could have failed every poll with Integration Health staying green.

---

## [1.2.0-dev15] - 2026-08-15 - Polling Engine: Follow-Up Refresh Execution During Polling Pauses

### Summary

Ensured follow-up refreshes execute even when periodic coordinator polling is paused.

### Changed

- **The follow-up refresh after Reboot and Reconnect now fires even while polling is paused.** §13 already required that an explicit user action must not be swallowed by the pause; the follow-up is part of the press, and while paused it is the only way the result is ever seen. Every other write path here already forced through the pause, so this was the exception.
- **Interval Shortcut Deferral**: The interval shortcut no longer applies while paused — the poll it would defer to returns cached data.

### Notes

- **Sibling Parity & Chore C-011**: `unifi_network_monitor` had the correct behavior already. Recorded as `x_proj_chores` C-011 and written into `dev_standards.md` §13 at **1.23.0**, so ZTE inherits the settled rule.

---

## [1.2.0-dev14] - 2026-08-15 - Polling Engine: Follow-Up Refresh After Reboot and Reconnect

### Summary

Scheduled deferred single refresh after router reboot and reconnect operations settle.

### Added

- **Reboot and Reconnect now schedule one refresh after the router comes back** — 60s and 20s respectively. The reading straight after either write is stale by definition, so without this the entities sat wrong until the next scheduled poll, twenty minutes by default.
- **Hardware Live Verification**: Verified live at the 20s mark: `CurrentConnectTime` 374 → 21, connected, no empty blocks.

### Notes

- **Declines in two cases.** While polling is paused, because a timer the user did not start is background polling — the write still happens, only the follow-up is suppressed. And when the delay would land after the next scheduled poll, which generalizes "only if the interval is greater than a minute".
- **Force Refresh Routing**: Routes through `async_force_refresh`, so pausing between the press and the timer does not swallow it. A second press replaces the pending refresh rather than queueing another, and unload cancels it before the logout.

---

## [1.2.0-dev13] - 2026-08-15 - Controls: Reconnect Button Fix Using Dual Dial Actions

### Summary

Replaced unsupported `net/reconnect` endpoint call with consecutive disconnect and connect actions.

### Fixed

- **Reconnect failed with `-1: Unknown` on every press.** `net/reconnect` is refused by this hardware even though the library exposes it and the router advertises the feature (`net_feature_switch.reconnect_switch` is `1`). A method existing in the library says nothing about the device accepting it.
- **Consecutive Dialup Action**: Now posts `dialup/dial` `Action: 0` then `Action: 1`. Verified live: `CurrentConnectTime` 135 → 5, serving again inside five seconds.

### Notes

- **Disconnect Wrapper Workaround**: The disconnect half has no public wrapper — `DialUp.dial()` hardcodes `Action: 1` — so it reaches through `_session.post_set` under a reasoned suppression. The connect half uses the public method.
- **Hardware Button Test**: Caught only by pressing the button. The suite passed, and so did the contract test, because the method genuinely exists.

---

## [1.2.0-dev12] - 2026-08-15 - Dependencies: Upstream Library Pin Bump to 2.0.1

### Summary

Pinned huawei-lte-api library dependency to version 2.0.1 and verified library contracts.

### Changed

- **Library pinned to `2.0.1`**, in `manifest.json` and `.validate/requirements_custom.txt`. 2.0.0 was tagged but never published to PyPI; 2.0.1 is the first available release of that line and is functionally equivalent.
- **No code change was needed.** All 32 library calls, all five enums, all four exception types and the `Connection` signature survive unchanged. `device.set_control` was already the spelling that outlives 2.0.0's removal of `reboot()` and `control()`.
- **Contract & Hardware Verification**: Verified against the installed 2.0.1 by `tests/test_library_contract.py`, then against the live router: 23 blocks returned, none empty, all 36 new entities resolving.
- **Still synchronous.** No async client, so the IQS `async-dependency` and `inject-websession` rules remain unachievable rather than merely unmet.

---

## [1.2.0-dev11] - 2026-08-15 - Sensor Expansion: Expanded Entity Set and Monthly Data-Usage Projections

### Summary

Added 38 new entities across eight endpoints and ported monthly data-usage projection calculations.

### Added

- **38 entities** across eight endpoints the integration had never called: six identity sensors, nine System sensors, four System binary sensors, eight Signal entities, the data-plan block, and a **Reconnect** button.
- **Projected Usage** — end-of-cycle forecast ported from `zte_router_5g`. Denominator floored at one day; no `state_class`, because the usage behind it is already in long-term statistics; `confidence` attribute.
- **Long-Term Statistics Sweep**: Long-term-statistics exclusion sweep, and `test_projection_has_no_state_class`.

### Fixed

- **Write Detector Stale Classification**: The write detector was blind to `reconnect`, a fourth unprefixed write, and reported the new classification as stale.
- **Entity Count Reconciliation**: `docs/all_sensors.md` carried two pre-existing count errors — SMS 22 rows under a header of 18, Clients 4 under 6.

### Notes

- **Elapsed Days Metric**: `elapsed_days` is wall-clock from `StartDay`, **not** `MonthDuration` — that field is connected time and would inflate the rate by whatever share of the cycle the router spent offline.
- **Attended Script Classification**: `net.reconnect()` has deliberately never been called. Classified ATTENDED.

---

## [1.2.0-dev10] - 2026-08-15 - Documentation: Huawei API Access Reference

### Summary

Documented complete Huawei API endpoint behaviors, error handling codes, and session degradation traps.

### Added

- **API Access Reference Document**: `docs/huawei_how_to_access.md` — organized by library endpoint, since this integration never speaks HTTP to the router. Records what is polled, what is readable and unused, what the hardware refuses, and the field formats that mislead.

### Notes

- **Admin Tier Absence**: There is no `admin` tier: ~90 of ~240 read methods answer `100003`, and supplying the password as `admin` changes nothing.
- **Bulk Query Session Degradation**: The session degrades under sustained bulk querying — a 240-method sweep reported `100003` for endpoints polled successfully every cycle.

---

## [1.2.0-dev9] - 2026-08-14 - Roadmap: Roadmap Task Alignment

### Summary

Synchronized project roadmap with completed write-classification and diagnostics deliverables.

### Changed

- **Roadmap Synchronization**: Removed two shipped entries (write-classification register; diagnostics verification). An IMEI-restore entry was added and then withdrawn — roadmap entries are the owner's call.

---

## [1.2.0-dev8] - 2026-08-14 - Localization: Stale Translation String Removal

### Summary

Removed orphan translation keys for removed hardware version and IMEI sensors.

### Fixed

- **Orphan Translation Cleanup**: `entity.sensor.hw_version` and `entity.sensor.imei` were defined in `strings.json` with no `translation_key` producing them, orphaned since `364942c` deleted both sensors on 2026-05-02. Sensor artifacts now reconcile 96/96/96.

---

## [1.2.0-dev7] - 2026-08-14 - Quality Scale: Rule Completeness and Structured Exemptions

### Summary

Added missing condition and trigger rules as structured exemptions in quality scale definition.

### Fixed

- **Rule Completeness Alignment**: `docs-conditions` and `docs-triggers` were absent; the file held 52 of the canonical 54. Both added as `exempt` — the integration registers no conditions and no triggers. An absent rule is not a low-priority gap, it is an unmeasured one.

---

## [1.2.0-dev6] - 2026-08-14 - Hardware Verification: Write Classification Register and Hardware Test Scripts

### Summary

Added write classification register and unattended and attended hardware verification scripts.

### Added

- **Hardware Verification Scripts**: `scripts/write_classification.py` classifying all eight writes, `scripts/hardware_check.py` with separate unattended and attended tiers, and ten tests.
- **Safety Classification Tiers**: SAFE holds only `logout`; everything else fails the "either resting state must be harmless" rule. `set_guest_wifi` is ATTENDED on evidence — the live guest SSID carries `WifiAuthmode: OPEN`.
- **Suppression Sweep Extension**: Suppression sweep extended to `scripts/`, which exposed a blind spot: the file-level ruff directive form matched nothing.

---

## [1.2.0-dev5] - 2026-08-14 - Diagnostics: Sanitizer Leak Fixes for Network and WiFi Secrets

### Summary

Closed diagnostics scrubber leaks for network identifiers and WiFi credentials.

### Fixed

- **Network & Credential Scrubber Leaks**: A live capture audited field by field found four leaks the rewrite had not: `Mccmnc` (published while the identical `current_plmn.Numeric` was redacted beside it), `Spn` (listed in the wrong case), `tac`/`scc_pci` (published while `cell_id` and `pci` were tokenized), and all WiFi key material including `WifiWpapsk`.
- **Pre-Fix Reproduction Proof**: Three of the four sat immediately next to a correctly-handled field. The pre-fix leak was reproduced to prove the new tests are not vacuous.

---

## [1.2.0-dev4] - 2026-08-14 - Controls: Guest-WiFi Parameter Preservation and Structured Exemptions

### Summary

Documented raw endpoint round-tripping for guest WiFi settings and updated quality scale comments.

### Changed

- **Guest WiFi Setter Bypass Rationale**: Recorded why `set_guest_wifi` bypasses the library's public setter: it posts only `Ssids` and `WifiRestart`, discarding `DbhoEnable` and `modify_guest_ssid`.
- **Structured Quality Scale Exemptions**: Three `quality_scale.yaml` exemptions converted to the structured `{status, comment}` form.

---

## [1.2.0-dev3] - 2026-08-14 - Code Quality: Masked-Errors Suppression Audit

### Summary

Audited suppressions across the codebase and improved contract sweep parsing for lambda receivers.

### Fixed

- **Class D Suppression Audit**: Class D suppression audit across the component. Closed a blind spot in the contract sweep, which matched `client.` literally and missed calls reached through a lambda parameter — 21 calls found where there were 22.

---

## [1.2.0-dev2] - 2026-08-14 - Documentation: Historical Changelog Sequence Backfill

### Summary

Backfilled changelog entries for unrecorded dev commits.

### Notes

- **Tag Increment Retrospective**: Entries `dev2` through `dev11` were written on 2026-08-15, after the fact. **Ten commits were tagged `[1.2.0-dev1]` in error** rather than incrementing, and the changelog was not updated as each landed — contrary to the project's own "one entry per phase, not one at the finish" rule. The commit tags are left as they are; these entries are the record.

---

## [1.2.0-dev1] - 2026-08-14 - Architecture and Resilience: Dead Library Calls, Unique ID Scoping, and Entity Cleanup

### Summary

Fixed non-existent library method calls, entry-scoped device tracker unique IDs with live migrations, and added entity cleanup actions.

Section §S of the August 2026 update plan — work raised by the `huawei-lte-api` 2.0.0 review and the Home Assistant device-tracker review. **Opens the `1.2.0` release line**, which also settles the long-standing divergence between `manifest.json` and this changelog.

### Fixed

- **Two library calls have never worked, on the pinned version.** Both were verified absent from the installed `huawei-lte-api` 1.11.0 — and from 2.0.0 — rather than inferred:
  - **Logout.** `api.py` called `self._connection.logout`. `Connection` has no `logout` method and never has. The call raised `AttributeError` straight into a `_LOGGER.debug` handler, so **every unload, reload and options change silently failed to close the router session**, which then expired on its own TTL. That matters on a device whose concurrent-session limit is the reason `api.py` holds a lock at all. The real method is `client.user.logout()`.
  - **Clear Traffic Statistics.** `api.py` called `client.monitoring.clear_traffic()`; the method is `set_clear_traffic()`. The button could not work.

  Both were hidden by `# type: ignore[attr-defined]` — the suppression silenced precisely the check that would have caught them. `clear_traffic` was hidden twice over, because its test asserted `clear_traffic.assert_called_once()` against a bare `MagicMock`, which creates any attribute on demand. **The suite enforced the defect.**

- **Device tracker unique IDs were not unique across config entries.** `ScannerEntity.unique_id` is a property returning the bare MAC address, and it wins over the `_attr_unique_id` this integration had been setting — so that line had been dead code all along, and the entity IDs were globally the client's MAC. Two Huawei routers seeing the same client mint the same id, and Home Assistant's response is to **refuse the second entity entirely** (`entity_platform`: *"does not generate unique IDs … ignoring"*). Not an `_2` suffix — that is entity-**id** behavior. The client would simply never appear under the second router.

  **Fixed without a breaking change.** The entity now scopes its own id, and a one-time `entity_registry.async_migrate_entries` in `async_setup_entry` rewrites the existing registry rows before any platform is forwarded. Because the row is rewritten rather than replaced, the **`entity_id`, name, area, enabled state and every customization are preserved** — automations and dashboards are unaffected. The migration is idempotent and scoped to `device_tracker`; every other platform has always built entry-scoped ids.

### Added

- **A library contract test.** Every `client.<group>.<method>` reference is extracted from `api.py` **by parsing the source**, then checked against the installed package. Not a hand-maintained list — forgetting to update a list is the exact failure being guarded against. This is what would have caught both dead calls, and it turns a future library bump into a red suite rather than a runtime `AttributeError`.

- **A suppression allow-list sweep.** Every `# type: ignore`, `# noqa` and `# pragma: no cover` must appear in `ALLOWED_SUPPRESSIONS` with a written reason; the sweep fails when the set grows, and a companion test fails on a dead entry or a token justification. Comments are found with `tokenize`, so directives quoted inside docstrings are not mistaken for live ones.

  **Ruff and mypy cannot cover this.** `RUF100` and mypy's `warn_unused_ignores` report a suppression that is *unnecessary*; they are silent on one that is doing real work because the error is real. Both were clean while two calls to non-existent methods sat behind `type: ignore`.

- **A `cleanup_unused_entities` action.** A `device_tracker` entity is created for every client the router has ever reported and nothing removed it, so a guest's phone seen once left a permanent entity. With a second router configured that stops being cosmetic. Modelled on `unifi_network_monitor`'s.

  **It previews by default** (`dry_run: true`). Two guards matter more than the feature: nothing is ever removed while `coordinator.data` is empty, and nothing is removed when the router reports zero clients — an outage would otherwise make every client look stale and delete the lot, which is irreversible.

- **A per-request transport timeout.** `Connection(timeout=REQUEST_TIMEOUT)`, deliberately well under `FETCH_TIMEOUT`. Previously a single hung endpoint consumed the entire 30-second poll budget and failed the whole update; now that endpoint fails alone and the other fourteen still return — and its absence is no longer silent, because the Integration Health sensor reports it as a degraded capability once it persists.

### Changed

- **`reboot` pre-migrated to `set_control(ControlModeEnum.REBOOT)`.** Library 1.11.0 carries `reboot()`, `control()` **and** `set_control()`; 2.0.0 removes the first two. Adopting the surviving spelling now means the eventual bump needs no code change here at all.
- **`hacs.json` now declares `"homeassistant": "2025.1.0"`**, so the minimum the README has always claimed is finally enforced. Before this, HACS would install on any version.
- **Every date written in the previous session was wrong** — recorded as 2026-08-09 when the work happened on 2026-08-14. 59 corrections across this changelog, `ROADMAP.md`, `value_min_max.md` and the tracking notes.

### Not done, and why

- **The `huawei-lte-api` 2.0.0 bump is blocked: the release is not on PyPI.** The GitHub tag exists, but the newest published version is 1.11.0 — confirmed against both `pip index` and the PyPI JSON API. Home Assistant installs requirements from PyPI, so pinning `2.0.0` would break every install. The pin was raised, verified to be uninstallable, and reverted. **All the code changes it would have required are already made**, so the bump becomes a two-line change whenever the package is published.
- **The six new 2.0.0 endpoints cannot be probed yet** — `onekey_diag`, `guesttime_setting`, `volte`, `acl`, `user.rule` and `wan_service_name` are all absent from 1.11.0. Blocked with the bump.
- **The public `wlan.set_multi_basic_settings()` was deliberately *not* adopted**, reversing the plan. An earlier comment claiming no public setter existed was false and has been corrected — but the public setter posts only `{'Ssids': …, 'WifiRestart': 1}` and discards every other top-level key. Probed against a live B535: the GET returns **`Ssids`, `DbhoEnable` and `modify_guest_ssid`**, so calling it would silently drop band-steering and guest-SSID state on every guest-WiFi toggle. Round-tripping the full response, as the existing code does, is the correct behavior; the `# noqa: SLF001` now says so and is on the reviewed allow-list.

### Recorded decisions

- **`quality_scale.yaml` exempt entries converted to the structured form.** Three rules carried a bare `exempt`; hassfest's schema requires `{status, comment}` and skips the check entirely for custom components, so nothing caught it. **Huawei was the only one of the four projects using the bare form** — ZTE and WiFi already use the structured one — so this was local divergence rather than a family gap.

  `stale-devices` stays exempt and the comment now says why, including the part that is easy to lose: the exemption **depends on** the `device_info` override keeping clients as entities rather than devices. Remove that override and HA 2026.9+ would create a device per client, at which point the rule becomes live. Two coupled decisions that previously lived in different files.

  `discovery` is exempt with an honest comment rather than a convenient one: SSDP discovery **is** technically possible here — core `huawei_lte` matches Huawei `InternetGatewayDevice` — but it would only pre-fill the host while credentials are still required. Worth revisiting rather than assumed closed.

- **The guest-WiFi write decision is now recorded in three places that a future reader will actually hit**: the call site in `api.py`, a new section in `docs/DEVELOPMENT.md`, and the assertion in `test_api.py` that guards it. The test previously enforced the decision without explaining it, so someone swapping to the public setter would have met a bare failure and could reasonably have "fixed" the test. It now says the swap is the bug.

### `masked_errors_check` audit — run last, as designed

Run after every other change in this batch, per §S-13 of the tracking notes: the queued work changes the surface the prompt audits, and the prompt is also the check on that work.

| Class | Result |
| :-- | :-- |
| **A** — swallowed exceptions | **1 accepted.** Every broad `except` in `api.py` re-raises, bar two: the logout teardown (best-effort by design, and the connection is discarded regardless) and the per-endpoint handler in `get_data`, which drops a failed optional endpoint. The second is deliberate **and no longer silent** — the Integration Health sensor reports it as a degraded capability once it persists. |
| **B** — silent auth timeouts | **None.** Session expiry is detected from typed exceptions and the `125002` / `125003` / `100003` codes, plus a time-based inactivity reset in `_ensure_client`. |
| **C** — mock-masked tests | **Mitigated rather than removed.** The API tests still mock the client, but every method name they assert is now independently verified against the installed package by the contract test, which is the layer that was missing. |
| **D** — suppressed directives | **3, all reviewed and allow-listed** with written reasons. Down from five, of which three were wrong. |

**The audit found one new defect — in the contract test written earlier the same day.** Its pattern matched the receiver literally as `client.`, so `lambda c: c.dial_up.set_mobile_dataswitch(...)` was invisible to it: one real library call, unswept, by a test whose whole purpose is to sweep them. The rule now keys on the endpoint-group names taken from `Client` itself, so a receiver of any name is covered, and the previously-missed call is pinned by name. Coverage went 21 → 22 calls.

That is the argument for running this prompt last rather than first, made concrete: it caught a hole in the very mechanism built to prevent the original bug.

- **Suite Status**: Suite **540 tests passing** (was 515), 100% line and 100% branch coverage, 0 partial branches, assertion audit PASSED, `ruff` lint and format clean, mypy standard and strict clean.
- **Clear Traffic Statistics is fixed but not yet exercised against hardware** — deferred to month-end at the owner's request, since it resets counters. The Reboot change is likewise unexercised by choice.

## [1.1.3-dev17] - 2026-08-14 - Documentation: HA Compatibility Guide Addition

### Changes

- **HA Compatibility**: Add new document `docs/ha_compatibility.md`to document HA compatibility, versus versus changes (including future planned deprecations).

## [1.1.3-dev16] - 2026-08-14 - Dependencies & CI: Validation Tooling Version Bumps

### Bumps

- **Validate Bump**: Update `zizmor` from 1.28.0 to 1.29.0
- **Validate Bump**: Update `mypy` from 2.1.0 to 2.3.0
- **Validate Bump**: Update `check-jsonschema` from 0.37.4 to 0.38.0
- **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.354 to 0.13.355

## [1.1.3-dev15] - 2026-08-14 - Documentation Phase: Repair Titles, Roadmap, Spelling, Sweep Table

Phase 3 of the August 2026 update plan — all documentation and recorded decisions in one phase and one lint run, deliberately after the code settled.

### Fixed

- **The two repair issues had no translations at all.** `coordinator.py` raises `auth_failed` and `conn_error` with `translation_key`s that had **no matching `issues` block** in `strings.json` or `translations/en.json` — so the Repairs panel showed the raw key rather than a title. Added both, written to `x_proj_checks` §3.4's two rules: **prefix the vendor**, because the Repairs panel shows every integration's entries together, and **do not assert a cause the user cannot check**. "Huawei router sign-in failed" and "Huawei router is not responding", neither blaming firmware.

  This was invisible to the shared cross-project document, which states in four separate rows that Huawei has no repair issues at all.

- **US spelling swept across shipped text.** Twelve occurrences in six files — `cancelled`/`cancelling`, `colour`, `favour`, `quantisation`, `parenthesisation`/`parenthesised`. `codespell` does not flag UK spellings, so this needed a targeted word list; a looser pattern matched `raises`, `noise` and `otherwise` and was narrowed before use. The Python identifier `CancelledError` is deliberately untouched.

- **Three more stale statements in `docs/DEVELOPMENT.md`.** It described Refresh Now as calling `async_request_refresh()` (changed in `[1.1.3-dev10]`), quoted the RSRP guard band as `-140 to -30` when the code and `value_min_max.md` both say `-150` , and described `number.py` as merely persisting the interval without mentioning that the debounced write is now flushed on removal.

### Changed

- **`docs/ROADMAP.md` reconciled against the code and against `roadmap_format.md`.** Two entries were stale: "Dynamic Polling Interval Slider" had **already shipped** as the `polling_interval` number entity, and "Static Test Sweeps Implementation" landed across this cycle. The **Done** group is removed per the format's direction not to backfill one from the changelog. Added the write-classification register, the first mutation run, per-endpoint strike budgets, the blocked diagnostics verification, the version-convention question, and the `FREQUENCY` unit-selector issue that had only ever been recorded in `AGENTS.md`. Asterisk bullets converted to dashes — the file had never passed `markdownlint`.

- **`AGENTS.md` gains a "Tests that will stop you" table.** Sixteen rows covering every coverage sweep, what it guards and why it exists, with the standing direction: **if one of these fails it has found something — do not reach for the allow-list first.** These tests fail when a *set grows*, so the failure looks unrelated to whatever was just changed, and the reflex is to suppress it.

- **`README.md`** documents the Integration Health sensor with its attribute table and an example automation (diffed against the implementation, not written from memory), records that **Refresh Now now works while Pause Polling is on**, and notes that a refused control change surfaces an error instead of silently reverting.

- **The `device_tracker` privacy surface is documented.** No sibling project has this platform, so there was no prior art to inherit. The README now states plainly that an entity is created per network client carrying its MAC, hostname and IP; that those attributes are excluded from long-term history; that a diagnostics download replaces every one of them with a stable placeholder; and that the entities can be disabled without affecting the rest of the integration.

- **`docs/all_sensors.md`** gains the Integration Health entity (System sub-device 23 → 24, total 121 → 122). Counts in that file are authoritative only after a `sensor_review` run against live Home Assistant; this edit adds the one known new entity rather than re-deriving the inventory.

### Recorded decisions

- **Four entities repeat their sub-device word** — `total_data` in Data, `signal_bars` and `signal_bars_nr` in Signal, `sms_storage_full` in SMS. **Deliberately not renamed.** Home Assistant never renames an existing `entity_id`, so the only beneficiary would be a new install while anyone referencing the current friendly name gets a silent break. `zte_router_5g` kept two for the same reason. Recorded under Declined in the roadmap; the convention applies to new entities from here.

### Verification

515 tests passing, 100% line and branch coverage, `ruff` clean, mypy standard and strict clean, `markdownlint` clean across every tracked Markdown file, `prettier` clean, `codespell` clean, 46 README links checked, all JSON schema-valid.

## [1.1.3-dev14] - 2026-08-14 - Diagnostic Health: Integration Health Sensor and Signal Guard Bands

### Summary

Added Integration Health sensor with drift detection and reconciled value min/max guard band boundaries.

### Added

- **Integration Health binary sensor (`dev_standards` Section 19).** A diagnostic `problem` sensor on the System sub-device, surfacing the failure Home Assistant does **not** catch: a poll that *succeeds* while the data is wrong.

  That failure mode is specific and real here. `api.get_data()` fetches fifteen endpoints and **silently omits any optional one that fails** — only `device_information` raises. So SMS, WiFi clients, monthly usage or the network operator can each disappear from the payload while the integration reports a clean update and the affected sensors simply go blank. Nothing anywhere said so.

  What it reports:
  - **Capability degradation** — an endpoint absent for three consecutive polls, named in plain language (`SMS messages`, `WiFi clients`), not by raw endpoint key. Strike-budgeted so a single dropped poll raises no alarm.
  - **Missing router data** — a `device_signal` block that is present and non-empty but carries **none** of `rsrp`, `rsrq`, `rssi`, `sinr`. That is the direct catch for a firmware field rename, and it is the highest-value check in the section. One recognized field is enough to clear it: a weak signal is not a renamed field.
  - **Total outage** — flagged on the **first** failure at cold start (there are no held values, so waiting out the budget would leave the user with a wholly unavailable integration and no explanation), and on the **third** at runtime.

  Three properties worth stating because each is easy to get wrong:
  - **The sensor is never `unavailable`.** `available` returns `True` unconditionally. The inherited `CoordinatorEntity.available` returns `last_update_success`, which would take the sensor down at exactly the moment it has something to say — and a user reads `unavailable` as "this sensor is broken", not "my router is down".
  - **The verdict is stored outside `coordinator.data`.** `data` is `None` before the first success and frozen at the last good values during an outage, so a verdict held there could never describe the failure that stopped it being updated. It lives on `coordinator.health_snapshot`, written on **both** the success and failure paths.
  - **The health computation can never crash the poll it diagnoses.** It is wrapped; any internal error degrades to "healthy/unknown" and logs at debug.

  The attribute names — `severity`, `issues`, `degraded_capabilities`, `drift`, `last_good_update` — are the **normative Section 19 contract**, not internal names. Users write templates against them, so a project spelling one differently silently breaks every example written for a sibling. Pinned by a test against the entity's own output.

- **Guard-band coverage sweeps.** `test_every_numeric_sensor_has_a_guard_band` with an empty exemption allow-list and a dead-entry check. The rule is deliberately narrow — a sensor must declare bounds only when it carries a **unit or a state class**, i.e. when Home Assistant treats it as a measurement. A wider first draft on a sibling project flagged forty sensors where the sensors were right and the rule was wrong.

### Fixed

- **`docs/value_min_max.md` reconciled against the code for the first time, in both directions.** It had drifted badly:
  - It documented guard bands on **Transmit Power** and **5G Transmit Power** (-30 to 40) that **did not exist in the code at all**. Now implemented. Note these fields can hold a multi-carrier string (`"PPusch:12dBm PPucch:5dBm"`), which the guard passes through untouched — the band applies to the simple-number case, which is where an implausible reading appears.
  - It **omitted roughly twenty bands that did exist** — every frequency, every bandwidth, all four data rates, 5G rank and CQI.
  - `cqi_0` carried a minimum but **no maximum**, while its 5G twin `5g_cqi_0` carried `[0, 16]`. The same quantity on different radios, disagreeing only because nobody had compared them. Aligned to `[0, 16]`.

  The document is now a per-key table generated from source and **pinned by a test** (`test_value_min_max_doc_matches_the_code`) that fails on an undocumented band, a documented band that does not exist, and any value mismatch. Verified non-vacuous by mutation. This is the check that was structurally impossible before: a guard band is never published as a state or an attribute, so no live query can observe one.

### Changed

- **`AGENTS.md` and `docs/DEVELOPMENT.md` corrected.** Both still stated that every platform sets `PARALLEL_UPDATES = 0`, which stopped being true in `[1.1.3-dev13]`. `AGENTS.md` also described sub-device linking as using `via_device`, which stopped being true in `[1.1.3-dev10]`. Both now describe what the code does, and `AGENTS.md` gains the per-platform table and the standing direction never to assert `info["via_device"]` in a test.
- **Constant Relocation**: Repair ids and the endpoint/health constants moved into `const.py` (`REPAIR_NAMES`, `ENDPOINT_NAMES`, `SIGNAL_CONTRACT_KEYS`, `HEALTH_STRIKE_LIMIT`), replacing literal domain strings in `coordinator.py`.

### Verification

**515 tests passing** (was 497), 100% line and branch coverage, 0 partials, assertion audit PASSED (0 of 453), mypy standard and strict clean, `ruff` clean.

## [1.1.3-dev13] - 2026-08-14 - UI and Concurrency: Action Icons and Platform Parallel Updates Policy

### Summary

Added action icons across services and codified parallel update limits per entity platform.

Phase 2 (second part) of the August 2026 update plan — the cheap ports and the decisions that need recording.

### Added

- **Action icons — the integration had no `services` block at all** while registering four actions. Action icons appear in the automation and script editors and in the Tools → Actions picker, so every one of this integration's actions showed the generic default while a sibling's carried theirs. Nothing was broken, which is why it went unnoticed. Added in the **nested** form (`{"service": "mdi:…"}`) that Home Assistant's current documentation shows — the flat form still renders but has nowhere to put per-`section` icons, and UniFi is the only project left on it.

- **A missing icon on the Refresh Now button, found by the new sweep.** `button.refresh` had neither an icon nor a `device_class`, so it rendered with the generic default; ZTE's equivalent has carried `mdi:refresh` all along. This is exactly what a coverage sweep is for — one offender out of 50-odd descriptions, invisible to review.

- **Icon coverage is now swept in both directions.** The only prior icon tests were two single-entity behavior tests for one sensor. Added:
  - every registered action has an icon, read from **`services.yaml`** rather than from a list in the test or from `icons.json` itself;
  - no icon entry names an action that is not registered, so a dead entry cannot accumulate invisibly;
  - action icons use the nested form;
  - every entity description has an icon or a `device_class`, read from **module source** across all seven platforms — two hand-maintained files can agree perfectly and both describe an entity that no longer exists.

- **`PARALLEL_UPDATES` decided per write path, and pinned.** The rule is that the constant is set deliberately, and that is not something a reader can verify: `0` from a considered decision and `0` from a copy-paste look identical. The decision is now a table in `tests/test_entity_hygiene.py` with its reasoning, and a second test fails if a new platform appears that the table does not cover.

  | Platform | Value | Why |
  | :-- | --: | :-- |
  | `button`, `switch`, `select` | **1** | Issue commands with a real-world effect. `api.py` already serializes every call behind an `asyncio.Lock` because concurrent calls answer "Busy" / `110001`; the lock is the actual safety mechanism and `1` states the same intent at the platform boundary. |
  | `number` | **0** | **Deliberately unlike `zte_router_5g`**, which sets `1` on every writable platform. The only number entity writes to `ConfigEntry.options`, which Home Assistant owns — no session to tear down, no command to duplicate. |
  | `sensor`, `binary_sensor`, `device_tracker` | **0** | Read-only and coordinator-driven; nothing to serialize. |

- **Secret pre-fill guards, ported from `zte_router_5g`.** `test_stored_secrets_are_never_pre_filled` and `test_no_field_leaks_the_stored_secret`, both parametrized over the user and edit schemas. **There is no defect here today** — the component has zero `suggested_value` uses — so these are a guard rather than a fix. They are worth having because the failure is silent: the screen looks correct and the stored password is exposed only when someone clicks the eye icon.

### Verification

**497 tests passing** (was 487), 100% line and branch coverage, 0 partials, mypy standard and strict clean, `ruff` clean, `icons.json` and `manifest.json` schema-valid.

## [1.1.3-dev12] - 2026-08-14 - Error Handling and Privacy: Write Failures, Repair Cleanup, and Diagnostics Scrubber

### Summary

Raised explicit errors on write failures, cleared orphaned repairs on unload, and implemented recursive diagnostics sanitizer.

Phase 2 (first part) of the August 2026 update plan — the standards defects that are not in the "confirmed four", plus the privacy rewrite. Tracked in `.notes/info/updates_202608/status_plan.md`.

### Fixed

- **Three write paths reported success having done nothing.** `HuaweiMobileDataSwitch.async_turn_on` / `async_turn_off`, `HuaweiGuestWifiSwitch` and `HuaweiRouterSelect.async_select_option` each caught `Exception`, logged it, and returned normally — so a refused write succeeded as far as Home Assistant was concerned, the control sprang back on the next poll, and the user's only evidence was a log line they had no reason to read. All three now raise `HomeAssistantError`, matching `button.py`, which already had this right.

  The guest-WiFi case was masked twice: the swallowed exception was followed by a refresh in a `finally`, which made a failed write look like a successful one that had merely been re-read.

  **This is a deliberate user-visible change.** A failed toggle now surfaces an error in the UI instead of silently reverting. That is the point.

  The post-write refresh now sits **outside** the error boundary in all three. Inside it, a transient failure while re-reading would report a write that had already succeeded as failed — inviting the user to retry a command with a real-world effect.

- **Repair issues outlived the entry that raised them.** `async_unload_entry` made no issue-registry call and there was **no `async_remove_entry` at all**. Deleting the integration with `auth_failed` raised left it in the Repairs panel permanently — `is_fixable=True`, offering a repair flow for an integration that no longer existed, with no coordinator left that could ever clear it. Added `clear_repairs()` on the coordinator, called on unload, and an `async_remove_entry` that clears them without going through `runtime_data` (which is gone by then).

  The two repair ids were **already entry-scoped**, so §3.8a of `x_proj_checks` does not apply here. The ids and their names are now named constants in `const.py` with the standing warning that renaming one orphans a live repair permanently.

- **A pending debounced polling-interval write was canceled rather than flushed.** `async_will_remove_from_hass` canceled the task without writing. The debounce is two seconds and a reload lands squarely inside it — an options change is enough to cause one — so a value the user had just set was discarded with nothing logged and no error. The pending value is now held separately and flushed on removal. No refresh is requested on that path: the entity is being torn down.

### Changed

- **`diagnostics.py` rewritten: 44 lines of key-name redaction → a layered scrubber.** The old module was a `TO_REDACT` set of twenty key names handed to `async_redact_data`, with the whole of `coordinator.data` poured through it. `async_redact_data` matches **by key name and does not recurse**, so everything below the top level was published verbatim — including `lan_host_info → Hosts → Host → […]`, the list carrying the **MAC address, hostname and IP of every device on the user's network**, and the SMS list carrying message bodies and sender numbers.

  This integration is more exposed than any sibling on exactly these two points: it is the only one in the family with a `device_tracker` platform, and one of two with SMS. The precedent for the failure is exact — `unifi_network_monitor` held `diagnostics: done` across two full IQS scans while leaking device MACs, user-assigned device names, internal IPs, the subscriber's ISP and third-party SSIDs.

  The replacement is layered and **recursive**: credentials and subscriber identifiers are blanked; IPs, MACs, hostnames, SSIDs and cell ids become stable tokens (`ip-1`, `mac-1`) so cross-references survive; SMS bodies are reduced to a length; and every remaining string is swept for anything address-shaped, as a structural backstop for keys the module does not enumerate — which is every key a future firmware invents. Everything diagnostically useful is preserved: model, firmware, hardware version, all signal metrics, band and channel, byte counters, uptime, connection status and failure counts.

  **Two false positives were caught by test, and are worth recording.** A first-draft sweep rewrote the firmware version `11.0.1.1(H192SP1C983)` as `ip-1(H192SP1C983)` — a four-part version parses as an IPv4 address — and the SMS timestamp `2026-08-14 10:00:00` as `2026-08-14 ip6-1`, because `10:00:00` reads as three hex groups. The rules were narrowed (octet bounds, and IPv6 now requires a `::` elision or the full eight-group form) and the genuinely ambiguous keys are named in `NEVER_SWEPT_KEYS`. An invented pattern that "usually" tells a version from an address would corrupt some other router's version string instead.

- **The diagnostics tests now assert the output rather than the mechanism.** The previous suite mocked `async_redact_data` and asserted it had been *called* with the right arguments — which is equally true of an implementation that redacts nothing useful, and is the exact shape that produced two false clean verdicts on UniFi. The replacement asserts the negative property structurally: fifteen distinctive identifiers, each checked against the **serialized** document so nested lists and dicts are covered, parametrized so a failure names the value that leaked.

### Verification

**487 tests passing** (was 453), **100% line and 100% branch coverage, 0 partials**, mypy standard and strict clean, `ruff` lint and format clean.

**Not yet verified against a real download.** The scrubber is unit-tested against a realistic payload, but confirming it against a regenerated diagnostics file **with real router data in it** needs a live instance and is parked — see §P-2 of `status_plan.md`. Reading the code is what produced UniFi's two false clean verdicts, so this is deliberately **not** claimed as closed.

## [1.1.3-dev11] - 2026-08-14 - Test Suite: 100% Branch Coverage and Concrete Assertions

### Summary

Closed 11 partial branches with unit tests and eliminated zero-assertion test passes.

Phase 1 of the August 2026 update plan — the test baseline. No source changes; this phase is entirely about what the suite can see.

### Added

- **Branch coverage is now 100% — eleven partial branches closed with nine tests.** A partial branch is a conditional where only one side has ever been taken; line coverage cannot see them, which is how this project sat at 100% lines with eleven of them. **None of the eleven was dead code**, which independently confirms the same result on `wifi_ssid_monitor` (12 of 12), `zte_router_5g` (11 of 11) and `unifi_network_monitor` (33 of 33). No new `# pragma: no cover` was added — the pragma changes the denominator, so it raises the number without anything being tested.

  The three largest were the uptime reboot-detection latches in `coordinator.py`. Every existing test hit the **first** poll, where all three latch; the steady-state path that runs on every subsequent poll was untested. The new test asserts the distinction that matters — the latched start times stay **frozen** rather than drifting forward each poll, which is what feeds the uptime-derived sensors.

  The rest, each stated as the behavior it now guards:
  - `device_tracker.py` — a malformed `lan_host_info` must not discard the clients in `wlan_host_list`. Written with two sources and the broken one **first**, so "skipped and continued" is distinguishable from "skipped and stopped".
  - `device_tracker.py` — a poll that finds no new client must not call `async_add_entities` at all.
  - `config_flow.py` — a router that reports no MAC under any of the three keys yields `mac: None` rather than an `AttributeError` surfacing as "unknown error".
  - `config_flow.py` — opening Reconfigure renders the form without contacting the router. Every prior test passed `user_input`, so the branch every user hits first was never taken.
  - `config_flow.py` — saving Options without renaming must not rewrite the entry title. `async_update_entry` with a title triggers listeners and a reload, so this is not cosmetic.
  - `binary_sensor.py` — the 5 GHz name fallback must skip the guest network. Set up so the guest is **enabled** and the real 5 GHz radio **disabled**, so matching the wrong one gives a different answer rather than the same one.
  - `switch.py` — the guest-SSID search walks past the primary SSIDs, in the order a real router lists them.
  - `sensor.py` — a truncated `(N…` band segment is skipped and parsing continues to the next segment.

### Changed

- **The four zero-assertion tests are closed, with no allow-list.** Each asserted only that a call did not raise, which is satisfied equally by the code doing the wrong thing quietly:
  - `test_debounced_apply_error` now asserts the write was **aborted rather than half-applied** — the coordinator interval is untouched, options are not rewritten and no refresh is requested. The previous form passed even if the failure came after persisting a value the user never confirmed.
  - `test_async_will_remove_from_hass_no_task` now asserts the task slot is still empty, which separates "there was nothing to cancel" from "something was created and canceled".
  - Both `logout`-with-no-connection tests now assert the no-op is observable — nothing dispatched to a thread, connection and client left as they were.

  `tests/zero_assertion_allowlist.txt` is deliberately **not** created. Every one of the four was expressible as a checkable outcome, which is what the audit's own guidance asks you to try before allow-listing.

### Verification

**453 tests passing** (was 444), **100% line and 100% branch coverage, 0 partial branches**, assertion audit **PASSED** (0 of 409), mypy standard and strict clean, `ruff` lint and format clean.

**This closes the last blocker on a family-wide gate.** `fail_under = 100` in `dev-workbench/workbench/python/pyproject.toml` is synced into every project and is all-or-none by design; WiFi, ZTE and UniFi reached zero partials on 2026-08-05, -07 and -08 respectively, and Huawei was the remaining one. That workbench change is a separate, deliberate four-project edit and is **not** made here.

## [1.1.3-dev10] - 2026-08-14 - Architecture and Data Integrity: Increasing State Classes, Modern Sub-Device Links, and Forced Refresh

### Summary

Converted resetting counters to total_increasing state classes, updated device links via compat shim, and implemented unrecorded attributes.

Phase 0 of the August 2026 update plan — the four confirmed defects that no sibling project has. Two were causing harm every day; one has an external Home Assistant deadline. Tracked in `.notes/info/updates_202608/status_plan.md`.

### Fixed

- **Four resetting counters were walking long-term statistics backwards.** `current_day_used`, `month_download`, `month_upload` and `month_total` were declared `SensorStateClass.TOTAL`. Under `TOTAL`, Home Assistant recognizes a reset **only** from a `last_reset` attribute this integration has never published — so every daily and every billing-month rollover was recorded as one large negative delta and subtracted from the statistics sum. All four are now `TOTAL_INCREASING`, which detects the drop to zero itself and needs no attribute. `total_download`, `total_upload` and `total_data` were already correct and are unchanged.

  **Existing history is not repaired by this change.** Home Assistant applies the new state class going forward only. Tools → Statistics offers a per-entity fix-up for the skewed periods.

- **Refresh Now, and nine other explicit user actions, did nothing while Pause Polling was on.** The coordinator short-circuited on the pause flag before fetching, and every user-initiated refresh went through a bare `async_request_refresh()` — so the action reported success and returned cached data at exactly the moment a fresh reading was wanted. A one-shot `async_force_refresh()` now sets a force flag that is consumed at the top of the update cycle and bypasses the pause; **scheduled polls still respect it**. All eleven call sites are routed through it: Refresh Now, Clear Traffic Statistics, resume polling, mobile data on/off, guest WiFi on/off, network mode, polling interval, delete SMS and delete all SMS.

- **The deprecated `via_device` identifier tuple is removed.** Home Assistant 2026.8 deprecates `DeviceInfo.via_device` and `async_get_device(identifiers=…)`; both are **removed in 2027.8**. A `_compat.py` shim, ported from `zte_router_5g` (originally `unifi_network_monitor`), feature-detects the replacement and emits a resolved `via_device_id` where available, falling back to the tuple on older Home Assistant. The integration stays floor-free — one behavior on 2026.7 and on post-2027.8 alike. Both call sites are converted: the sub-device builder in `helpers.py` and the Clients root registration in `__init__.py`.

- **Every entity attribute was being written to the recorder on every state change.** The component declared no `_unrecorded_attributes` anywhere. The SMS sensor republished the sender's phone number, message date and index each poll; the device tracker republished interface type, associated SSID and address source **once per connected client per poll**; the guest WiFi switch republished a static SSID string. All are now declared unrecorded — none is a time series, and all three are visible as current state where they are useful.

### Added

- **`tests/test_entity_hygiene.py`** — coverage sweeps rather than mechanism tests, so they fail when the set grows rather than when a path changes:
  - `test_no_sensor_uses_the_total_state_class`, backed by an **empty** `ALLOWED_TOTAL_STATE_CLASS`, so typing `TOTAL` into a new description is a test failure and exempting one is a reviewable act. With `test_allowed_total_state_class_has_no_dead_entries` so an exemption cannot outlive its sensor.
  - `test_every_entity_publishing_attributes_declares_unrecorded`, which discovers entity classes by inspection rather than from a list, so a new platform cannot be added without the sweep seeing it.
  - A "guard the guard" test beside each, because both sweeps pass vacuously if the set they inspect becomes empty.
- **`tests/test_compat.py`** — both branches of each shim forced by patching the detection flag, since the suite only ever runs against one Home Assistant version.
- **`assert_links_to_parent()` / `assert_is_root()` in `tests/conftest.py`.** Twelve tests asserted `info["via_device"] == (DOMAIN, …)` directly and were green only because the installed Home Assistant happened to take that branch. They now assert the link's **presence and exclusivity** rather than which key carries it. Verified non-vacuous by mutation: making the shim emit no link fails seven of them.
- **Coordinator Force Flag Tests**: Four coordinator tests covering the force flag: that a forced cycle really reaches the router while paused, that the flag is consumed after one cycle so the next scheduled poll still respects the pause, that it is set before the refresh is awaited, and that it is cleared when the request raises.

### Changed

- **`helpers.py`** gains `from __future__ import annotations` and hoists the function-local `CONF_HOST` import to module scope, which also clears a `TC004` lint error.
- **`api.py`** — the deliberate reach into `huawei_lte_api`'s session for the multi-basic-settings endpoint now carries an explicit `# noqa: SLF001` with its reasoning, rather than a project-local lint config change that the next shared sync would erase. A stale `# noqa: BLE001` on `logout` is removed.

### Verification

429 → **444 tests passing**, 100% line coverage, mypy standard and strict clean, `ruff check` clean (was 4 errors). Partial branches unchanged at **11** — none introduced by this work; closing them is the next phase.

## [1.1.3-dev9] - 2026-08-08 - CI and Test Tooling: Test Branch Coverage and Mutation Testing Setup

### Summary

Added branch coverage and mutmut mutation testing infrastructure, updated shared CI validation workflows, and refreshed branding.

### Bumps

- **Shared CI**: Bump `.github` Shared CI Validation via SHA from v2.0.6 to v2.0.10
- **Validate Bump**: Update `ruff` from 0.15.20 to 0.16.1
- **Validate Bump**: Update `zizmor` from 1.25.2 to 1.28.0
- **Validate Bump**: Update `codespell` from 2.42 to 2.43
- **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.346 to 0.13.354

### Changed

- **`release.yaml`**: Along with `.github`shared CI v2.0.10, added `release.yaml`to auto create and attached a zipfile to each new release, for download tracking purposes.
- **`hacs.json`:** Updated to add `filename:`and `zip_release: true`fields, for zipfile use, for download tracking.
- **PyTest Branch Coverage:** Added branch coverage to existing PyTest line coverage measurement. Added via shared sync `tasks.json`.
- **`mutmut`:** Added `mutmut` via shared Dockerfile base image for Mutation Testing. Added task to `tasks.json`via shared sync.
- **`ruff`Rules:** Updated `ruff`rules, via shared CI to match latest HA exclusions and inclusions.
- **Shared Sync Do Not Edit**: Added comments to several of the shared sync files to clarify they were shared and not to be edited locally.
- **AGENTS No git:** Updated `AGENTS.md` to clarify strict restrictive rules around write git use.
- **US UK Spelling**: Updated spelling to US standard (z vs s, color vs color etc), to match HA standard.
- **Tools not Dev Tools**: Changed References to "Developer Tools" to "Tools" to align with HA 2026.8+
- **`changelog_local` ToC**: Added Table of Contents to `changelog_local` (top-of-file) and to end of `CHANGELOG`.
- **Documentation**: the README's example automations now ignore `unknown` and `unavailable` states, to avoid false alerts from a HA restart or router reboot.
- **Icons and branding** refreshed.

## [1.1.3-dev8] - 2026-07-28 - Documentation: Automation Example Glitch Guards and Float Rounding

### Summary

Added glitch protection filters and template rounding to example automations in README.

Reinforced example automations in `README.md` to prevent false triggers during router reboots, polling glitches, or entity unavailability, and rounded numeric outputs.

### Changed

- **`README.md` Example Automations Glitch Protection**:
  - **`High Data Usage Alert`**: Fixed string-to-float template conversion by applying `| float(0) | round(0)` to daily and monthly data total templates to prevent unrounded decimal output.
  - **`Signal Quality Alert`**: Added `not_from: ["unknown", "unavailable"]` state trigger filters and annotated with a `note:` to prevent router reboots from triggering false degradation alerts.

---

## [1.1.3-dev7] - 2026-07-12 - Dependencies and Formatting: PHACC Dependency Bump and Spelling Alignment

### Summary

Bumped PHACC test framework and aligned documentation spelling with codespell standards.

### Bumps

- **Validate Bump**: Bumped pytest-homeassistant-custom-component from 0.13.345 to 0.13.346

### Changed

- **Docs**: Minor fixes to README for alignment with other project READMEs (clarification on disabling devices and/vs. entities)
- **Formats**: Codespell alignment, words like behavior and color etc.

## [1.1.3-dev6] - 2026-07-06 - CI and Workflows: Shared CI Workflow Bump

### Summary

Bumped shared GitHub Actions validation workflow to v2.0.6.

### Bumps

- **Shared .github CI Validation**: Bump .github Shared CI Validation via SHA from v2.0.5 to v2.0.6

## [1.1.3-dev5] - 2026-07-06 - Test Suite: 100% Test Coverage Restoration

### Summary

Fixed unit test failures and added missing test cases to restore 100% test coverage.

### Changed

- **PyTest Errors and Coverage**: The changes in dev4 below caused several of the existing PyTests to fail and also introduced new uncovered statements. Fixed and added tests to get to 100% coverage with all tests passing.

## [1.1.3-dev4] - 2026-07-06 - Code Quality: Core Ruff Lint Rule Alignment

### Summary

Aligned Ruff lint checks with Home Assistant Core rules, fixed exception flows, and added timezone awareness.

### Changed

- **Ruff Checks Extended**: As of shared CI Dev-workbench v2.2.1, Ruff checks have been extended to align with Home Assistant. This involves INcluding a wide range of checks and then EXcluding several items because of the wider range. In this project, that lead to 24 issues to be addressed.
- **Ruff Compliance Alignment**: Resolved 24 static analysis lint warnings in the custom component and test files under stricter Home Assistant Core rules:
  - **Exception Flow Refactoring (`TRY301` / `TRY300`)**: Isolated network data fetches from subsequent structure validation in `coordinator.py` and `api.py` to prevent raising exceptions inside try blocks. Moved return statements outside try blocks in `api.py`.
  - **Timezone Awareness (`DTZ005`)**: Replaced all naive `datetime.now()` calls in `api.py` session updates and mock setup in `tests/test_api.py` with timezone-aware `datetime.now(UTC)` using the Python UTC alias.
  - **Production Assertion Checks (`S101`)**: Replaced insecure assertions (`assert self.url is not None`) in `api.py` and `config_flow.py` with explicit check guards throwing `ValueError`.
  - **Defensive Error Handling (`BLE001` / `TRY401`)**: Converted generic exception catches on entity actions to traceback-preserving `_LOGGER.exception()` or explicit debug logs. Removed redundant exception variables from `_LOGGER.exception()` formatting signatures in `select.py`.

## [1.1.3-dev3] - 2026-07-06 - Quality Scale: IQS Static Check Addition and Tool Drift Auditor Update

### Summary

Added IQS static validation task, fixed upstream version drift checking, and reordered README sections.

### Changed

- **IQS Validation**: `dev-workbench` script `iqs_static_check.py` added via `tasks.json` now checks for Home Assistant Integration Quality Scale ( IQS ) compliance to 7 basic IQS rules.
- **Dev-WorkBench**: Updated the Check Drift script to account for the situation where the HA Core version online is ahead of the local version (dev-workbench v2.1.0-dev9).
- **Documentation**: Updated README.md , re-ordered some sections for logical flow and readability.

### Bumps

- **Validate Bump**: Bumped `pytest-homeassistant-custom-component` from 0.13.344 to 0.13.345

## [1.1.3-dev2] - 2026-07-03 - Actions: Default SMS Target Selection for Single-Router Setups

### Summary

Made entry_id parameter optional for SMS service actions when only a single router entry exists.

### Changed

- **SMS Actions Default to the Sole Router**: The `delete_sms`, `delete_all_sms`, and `get_sms_list` actions no longer require `entry_id`. When exactly one router is configured it is selected automatically; with more than one configured, `entry_id` is required and omitting it now raises a clear "specify entry_id" error instead of silently acting on an arbitrary router (`send_sms` already behaved this way). Implemented by relaxing the three service schemas and `services.yaml` to optional, and tightening `_get_coordinator` to auto-select only when a single entry is loaded. Added a test for the multiple-entry guard (single-entry fallback was already covered).
- **Documentation**: Updated the README to align as closely as possible with the ZTE 5G Monitor README.

## [1.1.3-dev1] - 2026-07-03 - Documentation: Alignment with ZTE Integration Standards

### Summary

Updated README and changelog documentation to match ZTE project structures.

### Changed

- **Docs**: Minor updates to README and CHANGELOG to align with changes made in ZTE Project docs.

## [1.1.2] - 2026-07-03 - Release: Refresh Now Button, Display Units, and Config Flow Hardening

### Summary

Added Refresh Now button, added suggested units and precision to 23 sensors, hardened config flow forms, and updated polling controls.

### Added

- **Refresh Now Button**: New System sub-device button that triggers an immediate data refresh.

### Changed

- **Display Units & Precision**: 23 sensors now display expected units and decimal places (data sizes in GB, data rates in Mbit/s, durations in hours, rounded signal/frequency values) while native values used for long-term statistics stay unchanged.
- **Polling Toggle Future Ready**: Turning off "Enable polling for changes" in the entry's system options now reliably stops scheduled polling and will satisfy the upcoming HA requirement (implicit `ContextVar` detection is being removed in HA 2026.8).
- **Disabled-by-Default Sensors**: User Capacity, Month Download (GB), and Month Upload (GB) are now disabled by default for new installs.

### Fixed

- **Password No Longer Exposed on Edit Screens**: The password field is no longer pre-filled or revealable on the Reconfigure/Options/Reauth screens — leave it blank to keep the current password, or enter a new value to change it.
- **Host Field Normalization**: A scheme (`http://`) or trailing slash entered in the Host field is now stripped before storage, preventing a malformed device link (e.g. `http://http://192.168.8.1`).

## [1.1.2-dev10] - 2026-07-03 - Documentation: UI Screenshots and Sensor Counts

### Summary

Updated README screenshots and reconciled sensor counts in documentation tables.

### Changed

- **Documentation**: Updated the README screenshots to include Refresh Now button and with higher resolution. Updated all_sensors.md and README.md to correctly reflect sensor counts and groups.

## [1.1.2-dev9] - 2026-07-03 - Tooling: Ruff Version Bump

### Bumps

- **Validate Bump**: Update Ruff from 0.15.19 to 0.15.20

## [1.1.2-dev8] - 2026-07-03 - Sensors: Disabled-by-Default Configuration on Three Sensors

### Changed

- **Disabled-by-Default Sensors**: Made sensors User Capacity (wifi_capacity), Month Download (GB) (month_download_gb), and Month Upload (GB) (month_upload_gb) disabled-by-default for new installs.

## [1.1.2-dev7] - 2026-07-02 - Coordinator: Explicit config_entry Registration for Polling Controls

### Summary

- **Explicit `config_entry` on the Coordinator**: Pass the config entry explicitly to `DataUpdateCoordinator` so Home Assistant reliably honours the "Enable polling for changes" system option and to satisfy the upcoming HA requirement (implicit `ContextVar` detection is being removed in HA 2026.8).

### Changed

- **Coordinator `config_entry`**: `HuaweiRouter5GDataUpdateCoordinator` now passes `config_entry=entry` to `super().__init__()`. This makes `self.config_entry` explicit, which is what HA core's `_schedule_refresh()` checks (`config_entry.pref_disable_polling`) to stop scheduled polling when the user sets **System options → "Enable polling for changes" = OFF**. Manual updates (`homeassistant.update_entity`, "Refresh Now", Pause-Polling off→on) still fetch. No behavior change on current HA — it removes reliance on implicit context detection, which HA logs as an error from **2026.8**. (Minimum HA is already 2025.1, so no version bump was needed.)

### Tests

- **Coordinator Config Entry Test**: Added a coordinator test asserting `coordinator.config_entry is entry`.

### Bumps

- **Shared .github CI Validation**: Bump .github Shared CI Validation via SHA from v2.0.4 to v2.0.5 (PR #21)

## [1.1.2-dev6] - 2026-07-02 - Sensors: Suggested Display Units and Precision on 23 Entities

### Summary

- **Suggested Display Units & Precision**: Applied Home Assistant's `suggested_unit_of_measurement` / `suggested_display_precision` to 23 sensors so the UI shows friendly units and sensible decimal places while native values (used for long-term statistics) stay canonical.

### Changed

- **Data Size Sensors (Bytes → GB)**: `total_download`, `total_upload`, `total_data`, `month_download`, `month_upload`, `month_total` suggest `GIGABYTES` at precision **1** (totals/monthly); `current_day_used`, `current_connection_upload`, `current_connection_download` suggest `GIGABYTES` at precision **2** (daily/session). Native unit stays `BYTES`.
- **Data Rate Sensors (B/s → Mbit/s)**: `current_download_rate`, `current_upload_rate`, `max_download_rate`, `max_upload_rate` suggest `MEGABITS_PER_SECOND` at precision **2**. Native unit stays `BYTES_PER_SECOND`.
- **Duration Sensors (s → h)**: `uptime`, `current_connection_duration`, `total_connection_time` suggest `HOURS` at precision **1**. Native unit stays `SECONDS`.
- **Frequency / Bandwidth (MHz)**: the 4 LTE/5G frequency and 4 LTE/5G bandwidth sensors now round to **0** decimal places (`suggested_display_precision=0`); unit unchanged (`MEGAHERTZ`).
- **Signal Strength (dBm)**: `rsrp`, `rssi`, `nr_rsrp` round to **0** decimal places; unit unchanged. (RSRQ/SINR in dB left fractional.)

### Notes

- **Native Unit Invariance**: Native units are unchanged in every case — only the display hint is added, so long-term statistics and the guard-band limits (defined in native units) are unaffected.
- **Legacy Sensor Retention**: The legacy `month_download_gb` / `month_upload_gb` sensors (already GB, disabled by default) were intentionally left as-is.

### Tests

- **Display Formatting Coverage**: Added parametrized coverage asserting the suggested unit/precision on all 23 affected sensors.

## [1.1.2-dev5] - 2026-07-02 - Controls and Security: Config-Flow Hardening and Refresh Now Button

### Summary

Normalized host input before storage, stopped exposing stored passwords on edit screens, and added Refresh Now button.

### Added

- **Refresh Now Button**: New System sub-device button that triggers an immediate coordinator refresh (`async_request_refresh`), complementing the existing Pause Polling switch and configurable polling interval.

### Changed

- **Host Normalization in Config Flow**: Added `_clean_host()` and applied it to all four config-flow steps (user, reconfigure, reauth, options) so a scheme prefix (`http://`/`https://`) or trailing slash entered in the Host field is stripped before it is stored in `entry.options`. Prevents the doubled root device `configuration_url` (`http://{host}` → `http://http://192.168.8.1`) that resulted from the default host including a scheme. The API layer's `_normalize_router_url` re-adds the scheme at runtime, so connectivity is unaffected.
- **Password No Longer Exposed on Edit Screens**: Split the config-flow schema into setup (`_user_schema`) and edit (`_edit_schema`). The password now uses a masked `TextSelector` and is left blank on Reconfigure/Options/Reauth — the stored value is never pre-filled or revealable via the UI eye icon. A blank submission keeps the stored password via `_merge_credentials()`; entering a value changes it.
- **Field Helper Text**: Added `data_description` guidance under the password field on the Reconfigure/Options screens ("Leave blank to keep the current password, or enter a new one to change it.").
- **Reconfigure Preserves Runtime Options**: `async_step_reconfigure` now merges into existing options (`{**entry.options, **merged}`) instead of replacing them, so `scan_interval` / `stop_polling` are no longer dropped when the connection details are reconfigured.

- **YAML Lint**: Added "document-start: disable" to .yamllint rule file, to stop warns/fails for "no --- at document start", which brings it in line with Home Assistant.
- **YAML Files**: Updated YAML files to remove any "---" document starts added.
- **Tasks.json**: Updated tasks.json, via hosts-tooling so that YAML-Lint only runs on git tracked files.
- **.gitignore**: Added scratch folders

### Tests

- **Config Flow & Controls Tests**: Added coverage for host cleaning, credential merge, URL-host stripping in the user flow, blank-password retention (reconfigure + options), and the new Refresh Now button. Updated the button setup test to expect three entities.

### Bumps

- **Validate Bump**: Updated `ruff` from 0.15.16 to 0.15.19 (PR #16)
- **Validate Bump**: Bumped `pytest-homeassistant-custom-component` from 0.13.326 to 0.13.344
- **Validate Bump**: Bumped `check-jsonschema` from 0.37.2 to 0.37.4

## [1.1.2-dev4] - 2026-06-18 - CI Infrastructure: Validation Tooling Upgrade and Dev-Workbench Migration

### Summary

Reorganized validation workflows to consume shared dev-workbench configs and improved CodeQL and task definitions.

### Changed

- **dev-workbench**: Moved CI Validation and Sync to dev-workbench system, with major restructure of files and folders.
- **CI Local Tasks**: Reordered local tasks.json, added color for pass/fail.
- **CI Validation Bump**: Shared CI validation bumped to v2.0.3. No user changes in this release, background/infrastructure only.
- **CI Validation Bump**: Shared CI validation bumped from v2.0.1 to v2.0.2
- **CI Coverage Report**: Removed the pytest coverage report as it required extra permissions and is separate to the coverage badge, which is what is really required.
- **CodeQL**: CodeQL shared config and local caller modified to detail permissions to that Zizmor will pass
- **CodeQL**: Added a shared CodeQL validation config to the shared validation repo, pulled into each project, incl this one.
- **Validation Config**: Fixed use of .prettierrc.json
- **Link Check**: Updated markdown-link-check to ignore .notes/ and .shared/ links in projects as these are excluded.
- **Validation Config**: Changed from .prettierrc.js to .prettierrc.json to allow GitHub.com CodeQL to run without errors
- **.gitignore**: Multiple updates to .gitignore
- **AGENTS.md**: Added AGENTS.md to repo root

## [1.1.2-dev2] - 2026-06-11 - Validation Framework: Tooling Sync System and Environment Matrix

### Summary

Implemented centralized validation version matrix and synchronized generic devcontainer configurations.

### Changed

- **Validation Sync**: Moved to a better system and process to keep validation (lint/format/test) tools in sync, across PlayFaster projects and between the projects and what Home Assistant uses.
  - .validate/version_matrix.json added as the definitive source of tool version use.
  - Several Env: entries added to .vscode/tasks.json for tool sync and checking.
  - .validate/requirements_test.txt pulled as generic, with all tools pinned to versions, and requirements_custom.txt used to add project specific items.
  - As part of the sync, docker-compose.yml and devcontainer.json are now generic, with a .env file holding project specific info and a docker-compose.override.yml holding additional, project specific steps.
  - HA Manifest and HACS schema files updated.
- **DependaBot**: Bumped Ruff from 0.15.12 to 0.15.16

## [1.1.1] - 2026-06-07 - Release: Startup Race Fixes, Session Management, and Timestamp Precision

### Summary

Fixed URL normalization startup race, added proactive session refresh for SMS services, latched reboot timestamps, and cleaned long-term statistics.

### Fixed

- **Integration startup failure on HA reboot**: Eliminated a transient import race in the `url_normalize` → `idna` → `uts46data` dependency chain. On cold HA startup, the integration could fail with `ImportError: cannot import name 'uts46data'` and would not recover without a full HA restart. Replaced with a stdlib-only URL normalization helper.
- **HA 2026.6 deprecation warning**: Updated `ScannerEntity` import to the canonical `homeassistant.components.device_tracker` path, eliminating the HA 2026.6 startup warning and preventing a hard failure when the deprecated alias is removed in HA 2027.6.
- **SMS actions failing after inactivity**: Calling SMS services (`send_sms`, `delete_sms`, etc.) after ~2 minutes of inactivity resulted in `100003: No rights` errors. Fixed with proactive session reset (100-second inactivity threshold) and automatic single retry on session expiry.
- **Uptime/connection timestamp drift**: Replaced the polling-based uptime calculation (which recomputed `now() − uptime` on every poll) with a reboot-detection latch. Boot and connection start times are now computed once and frozen, eliminating clock-rate drift and backward jumps at minute boundaries.
- **Startup validation warning**: Added the required `CONFIG_SCHEMA` declaration to `__init__.py`, resolving a hassfest validation warning on integration setup.
- **Button failures invisible to automations**: Reboot and Clear Traffic buttons previously caught API errors silently. Both now raise `HomeAssistantError` so automations can detect and respond to failures.
- **Device tracker crash resilience**: Replaced broad try-except blocks in `device_tracker.py` with explicit `None` guards matching the pattern used by all other platforms.
- **Diagnostics crash on early query**: Added a `coordinator.data or {}` guard in `diagnostics.py` — previously, opening the diagnostics panel before the first successful poll caused a crash.

### Changed

- **Dynamic entity icons**: All entity icons migrated to HA's `icons.json` translation system. Signal bars (1–3), battery (10–100%), and SMS unread sensors now display context-aware icons that change automatically based on sensor value or state.
- **Long-term statistics cleanup**: Removed `state_class` from 32 sensors that were incorrectly generating Long Term Statistics entries — specifically frequency/bandwidth sensors, SMS count sensors, connection duration sensors, and data rate sensors. These sensors report instantaneous or cumulative values that are not suitable for HA's statistics pipeline.

## [1.1.1-dev24] - 2026-06-07 - Test Coverage: 100% Project Statement Coverage

### Summary

Added edge-case test coverage across switch, number, binary_sensor, config_flow, and device_tracker platforms to reach 100% statement coverage.

### Added

- **100% Project-Wide Test Coverage**: Closed the last 10 uncovered statements across 5 source files by writing 10 new tests in existing test files. No source code files were modified.
  - `switch.py` (3): Normalization when `Ssid` is a single dict in `_is_on` and `extra_state_attributes`, and fallthrough `return {}` when no guest SSID is found.
  - `number.py` (2): `async_will_remove_from_hass` entity lifecycle cleanup — both with and without a pending `_refresh_task`.
  - `binary_sensor.py` (3): Single-dict `Ssid` normalization for `HuaweiWifi24GStatusSensor` and `HuaweiWifi5GStatusSensor`; `data=None` guard for `HuaweiEndcRestrictedSensor`.
  - `config_flow.py` (1): Successful reauth path — `async_step_reauth` when a valid config entry exists.
  - `device_tracker.py` (1): `_host_data` returns `None` when `coordinator.data` is `None`.
  - Total coverage: 99% → 100% (1420/1420 statements). All 383 tests passing.

## [1.1.1-dev23] - 2026-06-07 - Type System: ScannerEntity Import Placement and Core MyPy Alignment

### Summary

Realigned project MyPy configuration with Home Assistant internal flags and resolved ScannerEntity import suppression formatting deadlock.

### Fixed

- **`ScannerEntity` Import — mypy / ruff / Line-Length Deadlock Resolved**: The `# type: ignore[attr-defined]` suppress comment introduced in dev22 was landing on the wrong line and therefore never suppressed the error. The full chain of causation:
  1. **Why the import is multi-line**: The single-line form (`from homeassistant.components.device_tracker import ScannerEntity  # type: ignore[attr-defined]`) is 95 characters — over the 88-char `line-length` limit. ruff therefore always expands it to multi-line.

  2. **What ruff does to the comment on expansion**: When ruff expands a single-line import to multi-line form, it moves any trailing comment from the import statement onto the last imported member line. The result was:

     ```python
     from homeassistant.components.device_tracker import (
         ScannerEntity,  # type: ignore[attr-defined]   ← comment on member line (line 7)
     )
     ```

  3. **Where mypy attributes the error**: mypy reports `[attr-defined]` on the `from` line (the statement opener, line 6), not on the member line (line 7). A `# type: ignore` comment on line 7 has no effect on an error reported on line 6 — mypy's line-matching is exact. So the error was never suppressed and pre-commit mypy failed.

  4. **Why this was also a contradiction in the earlier config**: In the config before dev23, the `homeassistant.*` override lacked `no_implicit_reexport = true`, so basic mypy (no `--strict`) never raised `[attr-defined]` at all. That made the `# type: ignore[attr-defined]` simultaneously needed (strict mode) and unused (basic mode), triggering `[unused-ignore]` in basic mode. Adding `no_implicit_reexport = true` to the override (see Changed below) resolved the basic/strict split — both modes now raise `[attr-defined]`, so the ignore is always in use.

  5. **The fix**: Use the multi-line form with the `# type: ignore[attr-defined]` on the `from (` line, not the member line:

     ```python
     from homeassistant.components.device_tracker import (  # type: ignore[attr-defined]
         ScannerEntity,
     )
     ```

     Verified in the devcontainer: running `ruff format` on this exact form returns "1 file already formatted" — ruff does not move a comment that is already on the `from (` line (it only moves comments to the member line when *expanding* a single-line import). Running mypy against this form returns "no issues found" — the suppress comment is on the same line as the reported error.

  6. **`warn_unused_ignores = false` override removed**: The per-file override for `custom_components.huawei_router_5g.device_tracker` that disabled `warn_unused_ignores` was removed. It was only needed while basic and strict mypy disagreed on whether `[attr-defined]` fired. With `no_implicit_reexport = true` now applied consistently, both modes raise the error and the ignore is always used — the override served no further purpose.

### Changed

- **`pyproject.toml` — mypy Configuration Realigned with HA's Internal `mypy.ini`**: The project's `[tool.mypy]` section has been restructured to closely match HA's auto-generated `mypy.ini` (produced by `script/hassfest -p mypy_config`). This ensures the pre-commit mypy hook, and the project's basic `mypy custom_components/` check, run under materially the same conditions as HA's own integration quality checks. The goal is for any type errors caught here to be errors HA itself would also catch — and vice versa.

  **Flags added** (HA applies these globally; the project previously lacked them):

  | Flag | Why added |
  | --- | --- |
  | `platform = "linux"` | Matches HA's platform assumption; eliminates platform-specific type divergence |
  | `local_partial_types = true` | Prevents deferred variable typing (e.g. `x = []` with no annotation) |
  | `strict_bytes = true` | Stricter bytes/str distinction |
  | `warn_incomplete_stub = true` | Surfaces partially-typed stubs that could produce misleading "no error" results |
  | `disallow_incomplete_defs = true` | Flags functions with only some arguments annotated |
  | `disallow_untyped_calls = true` | Flags calls into untyped functions (catches missing annotations in third-party wrappers) |
  | `enable_error_code = ["deprecated", "ignore-without-code", "redundant-self", "truthy-iterable"]` | HA's four enabled codes. Notably `ignore-without-code` requires every `# type: ignore` to carry a specific error code — bare `# type: ignore` comments are now an error |

  **Flag changed**:

  | Before | After | Why |
  | --- | --- | --- |
  | `ignore_missing_imports = true` | `disable_error_code = ["annotation-unchecked", "import-not-found", "import-untyped"]` | HA's approach is targeted error-code suppression rather than a blanket flag. Effect is functionally similar for missing stubs but matches HA's convention exactly |

  **Flag removed**:

  | Flag | Why removed |
  | --- | --- |
  | `disallow_any_generics = true` (global) | HA only applies this to ~10 specific HA core modules (auth, core, helpers), not globally. Keeping it global made the project stricter than HA on generics without a matching rationale |

  **`homeassistant.*` override updated**:

  | Change | Detail |
  | --- | --- |
  | Removed `implicit_reexport = true` | This was an incorrect addition from a prior fix attempt. It contradicted HA's own `no_implicit_reexport = true` policy for HA modules and masked potential import errors across all of `homeassistant.*` |
  | Added `no_implicit_reexport = true` | Matches HA's own `[mypy-homeassistant.*] no_implicit_reexport = true` exactly. HA explicitly enforces that its modules only export names declared in `__all__`. Setting this in the project's override causes both basic and strict mypy to apply the same rule when the project imports from HA — surfacing cases where HA's public API surface doesn't match its declared exports (such as the `ScannerEntity` gap) |
  | Kept `ignore_errors = true` | Project-specific necessity: prevents HA's internal type errors from surfacing in the project's checks. HA is responsible for its own type correctness |
  | Kept `follow_imports = "silent"` | Project-specific: avoids walking all of HA's source tree on every type check, keeping mypy runs fast |

  **Net result**: both `mypy custom_components/` (basic) and `mypy custom_components/ --strict` pass with zero errors. The pre-commit mypy hook (which runs basic mode) is now consistent with HA's own integration quality checks.

  **Note**: `ScannerEntity` is re-exported in `homeassistant/components/device_tracker/__init__.py` via `from .config_entry import ScannerEntity  # noqa: F401` without `__all__`. HA's own mypy (`no_implicit_reexport = true` for `homeassistant.*`) would reject this if HA's internal code used the public path — which is why HA's own code imports `ScannerEntity` from `config_entry` directly. The `# type: ignore[attr-defined]` in `device_tracker.py` documents this HA inconsistency and should be removed once HA adds `ScannerEntity` to `device_tracker/__all__`.

## [1.1.1-dev22] - 2026-06-07 - Stability and Compatibility: Stdlib URL Normalization and Deprecation Update

### Summary

Replaced third-party url-normalize dependency with stdlib URL normalizer and updated ScannerEntity import path.

### Fixed

- **`url_normalize` Startup Race Eliminated**: Replaced the `url_normalize` third-party library with a private `_normalize_router_url()` helper in `api.py` using stdlib `urllib.parse`. The `url_normalize` → `idna` → `uts46data` import chain was susceptible to a transient Python module initialization race during HA's concurrent startup, causing `ImportError: cannot import name 'uts46data'` on reboot. The integration would not recover without a full HA restart. The stdlib replacement covers all real-world router URL forms (bare IP, missing scheme, trailing slash, uppercase scheme, port) with no external dependencies and no UTS46 exposure.
- **`ScannerEntity` Deprecation Warning Suppressed**: Updated `device_tracker.py` to import `ScannerEntity` from `homeassistant.components.device_tracker` (the canonical path since HA 2026.6) rather than the deprecated alias at `homeassistant.components.device_tracker.config_entry`. Eliminates the HA 2026.6 log warning; prevents a hard failure when the alias is removed in HA 2027.6.
- **`manifest.json` Requirements**: Removed `url-normalize==3.0.0` from `requirements` following the stdlib replacement above.

### Added

- **`test_normalize_router_url` Parametrized Test**: Added 7-case test in `test_api.py` covering bare IP, well-formed URL, trailing slash, uppercase scheme, port-only (no scheme), port with scheme, and leading/trailing whitespace — replacing the implicit coverage that `url_normalize` provided via its own library tests.

### Changed

- **README Emoji Consistency**: Replaced all VS16 compound emoji in headings and ToC links with always-color single-codepoint alternatives (`⚙️`→`🔧`, `🗑️`→`❌`, `⚠️`→`❗`, `⏱️`→`🔁`, `✉️`→`💬`, `⏯️`→`🔁`, `🛠️`→`🔩`, `🎛️`→`🔘`); moved License badge out of heading; standardized Use Cases icon to `🎯`.

## [1.1.1-dev21] - 2026-06-02 - Session Management: Inactivity Reset and Exception Syntax Compatibility

### Summary

Added proactive session reset thresholds and parenthesized exception tuples for Python 3.12+ compatibility.

### Fixed

- **Proactive & Reactive Session Stability**: Implemented proactive inactivity-based session resetting (100-second threshold) and a reactive auto-retry wrapper in `HuaweiRouter5GAPI` to prevent `100003: No rights (needs login)` errors during SMS actions.
- **`asyncio.to_thread` Mock Compatibility**: Wrapped operations in a zero-argument lambda to prevent `TypeError` when test mocks expect `asyncio.to_thread` to receive only one positional argument.
- **Python Exception Syntax**: Fixed syntax errors on Python 3.12–3.13 by parenthesizing exception tuples (`except (ValueError, TypeError):`) in `helpers.py` and `sensor.py`.
- **Undefined Name `HuaweiRouter5GOptionsFlow`**: Resolved `F821` undefined name lint error in `config_flow.py` by adding `from __future__ import annotations`.
- **Mypy Strict return type**: Resolved mypy strict type check error in `api.py` by casting the `get_sms_list` return value to `dict[str, Any]`.

## [1.1.1-dev20] - 2026-05-25 - Entity Configuration: Long-Term Statistics Cleanup Across 32 Sensors

### Summary

Removed state_class from 32 non-cumulative and rate sensors to prevent recorder statistics clutter.

### Changed

- **Sensors**: Removed `state_class` from 32 sensors to prevent non-critical sensors from generating Long Term Statistics entries. Removed from: `battery`, `current_connection_duration`, `total_connection_time` (system); `lte_uplink_frequency`, `lte_downlink_frequency`, `lte_uplink_bandwidth`, `lte_downlink_bandwidth`, `5g_uplink_frequency`, `5g_downlink_frequency`, `5g_uplink_bandwidth`, `5g_downlink_bandwidth` (signal); `current_download_rate`, `current_upload_rate`, `max_download_rate`, `max_upload_rate`, `current_connection_upload`, `current_connection_download`, `month_download_gb`, `month_upload_gb` (data); `sms_inbox_device`, `sms_outbox_device`, `sms_drafts_device`, `sms_deleted_device`, `sms_capacity_device`, `sms_unread_sim`, `sms_inbox_sim`, `sms_outbox_sim`, `sms_drafts_sim`, `sms_capacity_sim`, `sms_messages_sim`, `sms_new` (SMS).

## [1.1.1-dev19] - 2026-05-25 - Error Handling: Button Action Exception Raising

### Summary

Updated button press handlers to raise HomeAssistantError on failures for automation visibility.

### Fixed

- **`button.py` `async_press` handlers now raise `HomeAssistantError` on failure**: `HuaweiRebootButton` and `HuaweiClearTrafficButton` previously caught API exceptions, logged them, and returned silently — meaning automations calling `button.press` would succeed with no indication of failure. Both handlers now `raise HomeAssistantError(...) from err`, consistent with the service handler pattern (`send_sms`, `delete_sms`, etc.). `logging` import and `_LOGGER` removed from `button.py` as no longer needed.

### Changed

- **`action-exceptions` IQS compliance PARTIAL→DONE**: Closes the last Silver tier gap for `huawei_router_5g`. Scorecard updated (DONE 46→47, PARTIAL 1→0). `ha_quality_standard.md` v1.9.1 and `next_steps_20260525.md` updated accordingly.
- **`test_button.py` error-path tests updated**: `test_reboot_button_press_error` and `test_clear_traffic_button_press_error` now assert `HomeAssistantError` is raised (with match strings) rather than asserting no exception propagates.

## [1.1.1-dev18] - 2026-05-25 - Documentation: Entity Documentation and IQS Matrix Alignment

### Summary

Documented 6 uncataloged entities in all_sensors.md and reconciled quality_scale metadata.

### Added

- **6 entities documented in all_sensors.md**: Mobile Data (Switch), Preferred Network Mode (Select), SIM Card Status (Binary Sensor), Roaming Status (Binary Sensor), 5G Uplink Frequency (Sensor), 5G Downlink Frequency (Sensor) — all were present in HA output but missing from documentation.

### Changed

- **IQS compliance matrix (v1.9.0)**: Full SCAN=Full pass for `huawei_router_5g`. `action-exceptions` downgraded DONE→PARTIAL (button `async_press` handlers log errors but do not raise `HomeAssistantError`). Scorecard updated (DONE 47→46, PARTIAL 0→1).
- **quality_scale.yaml corrected**: `brands` and `integration-owner` changed from `exempt` to `done` (both are implemented). `async-dependency` and `inject-websession` added as `todo` (were missing from Platinum tier).
- **all_sensors.md entity counts updated**: System 19→22, Signal 46→49 to reflect newly documented entities.

### Fixed

- **SMS key backtick formatting in all_sensors.md**: 4 rows in the SMS Device section had malformed Key fields (`key"` instead of `` `key` ``) causing incorrect markdown rendering.

## [1.1.1-dev17] - 2026-05-24 - Documentation: README Automations and Icons Alignment

### Summary

Added additional automation examples and aligned icon usage in README.

### Changed

- **Documentation**: Additional updates to README, more automation examples, more icons. Consistency with ZTE project README.

## [1.1.1-dev16] - 2026-05-24 - Test Suite: 100% Coordinator Test Coverage

### Summary

Added unit tests for reboot detection latches and error handling in coordinator.py.

### Added

- **Coordinator test coverage to 100%**: Added 8 new test functions for uptime latch blocks (system boot time, connection start time, total connection origin — each with first-latch and reboot-detection scenarios) and the timeout-after-max-failures `UpdateFailed` path. coordinator.py coverage raised from 79% to 100%, total project coverage to 99%.

## [1.1.1-dev15] - 2026-05-24 - Sensor Accuracy: Reboot Timestamp Latches and Divisor Correction

### Summary

Replaced polling-based uptime calculations with frozen reboot latches and corrected gigabyte calculation divisors.

### Fixed

- **Uptime timestamp drift**: Replaced `_get_timestamp()` (naive `now() − uptime` recomputed every poll) with a reboot-detection latch in the coordinator for all three timestamp sensors (`uptime_timestamp`, `current_connection_timestamp`, `total_connection_timestamp`). Boot/start times are now computed once and frozen; the latch re-fires only when the counter drops by more than 30 seconds (genuine reset). Eliminates clock-rate divergence drift and the minute-boundary backward jumps caused by the prior truncation approach. Six latch fields persisted to `entry.data` so timestamps survive HA restarts.
- **`month_download_gb` / `month_upload_gb` GB/GiB mismatch**: Both sensors were dividing bytes by `1024³` (producing GiB) while declaring `native_unit_of_measurement=GIGABYTES` (GB). Corrected divisor to `1,000,000,000` — fixes ~7.4% under-reporting (e.g. actual 133 GB was displayed as 124 GB).
- **`dict` → `dict[str, Any]` mypy `[type-arg]` error** in `coordinator.py` on the `entry_data_updates` local variable.

## [1.1.1-dev14] - 2026-05-24 - Dependencies: Validation Toolchain Bumps

### Summary

Bumped shared validation workflows, Zizmor, and python-typing dependencies.

### Changed

- **Dependabot**: Bump PlayFaster/.github shared validation from v1.02 to v1.04
- **Dependabot**: Bump [zizmor](https://github.com/zizmorcore/zizmor-pre-commit) from v1.24.1 to 1.25.2
- **Dependabot**: Bump [python-typing](https://github.com/cdce8p/python-typing-update) from v0.6.0 to 0.8.1

## [1.1.1-dev12] - 2026-05-11 - Code Quality: Fetch Timeout Constant and Platform Guard Hardening

### Summary

Extracted FETCH_TIMEOUT constant and hardened null guards in diagnostics and device tracker.

### Added

- **Code Review**: Carried out a code review, implemented several improvements.

### Changed

- **Extracted `FETCH_TIMEOUT` constant**: Moved the hardcoded 30-second fetch timeout value from `coordinator.py` to a named constant `FETCH_TIMEOUT = 30` in `const.py` for discoverability and reuse.

### Fixed

- **Duplicate assert in `api.py`**: Removed a duplicate `assert client is not None` statement — copy-paste error with no runtime impact.
- **Diagnostics None guard**: Added `coordinator.data or {}` guard in `diagnostics.py` to prevent crash if diagnostics is queried before the first successful coordinator poll. Updated test assertion accordingly.
- **Device tracker exception handling**: Replaced overly broad try-except blocks in `device_tracker.py` with `isinstance` guards and early-return `None` checks. The old code wrapped `.get()` chains that already supplied default empty dicts — the try-except was dead code for normal data shapes but masked the real issue when `coordinator.data` was `None`. Added explicit `if not data` guards in both `_get_entities()` and `_host_data()` matching the pattern used by all other platforms.

### Documentation

- **Updated `DEVELOPMENT.md`**: Clarified Python 3.14 `except A, B:` comma syntax behavior — it is now valid multi-catch per PEP 3111 on Python 3.14+, but ruff with `target-version = "py314"` will auto-format to it. Added guidance on pinning `target-version = "py313"` for backward compatibility.

## [1.1.1-dev11] - 2026-05-11 - UI and Icons: Centralized icons.json Migration

### Summary

Removed inline icon declarations from select and button platforms in favor of icons.json.

### Changed

- **Final icons.json cleanup**: Removed last inline `icon=` declarations from `select.py` and `button.py` — all entity icons are now served exclusively via `icons.json`. Previous rounds had already migrated `sensor.py`, `binary_sensor.py`, and `switch.py`; this completes the migration for all 6 entity types (sensor, binary_sensor, switch, select, button, number).

### Fixed

- **Test assertions aligned with icons.json approach**: Updated 4 icon assertions in `test_binary_sensor.py` and `test_coverage_ext.py` to expect `sensor.icon is None` — icons are now resolved by the HA frontend from `icons.json`, not via Python `@property icon`. The `HuaweiBestConnectionSensor` no longer declares an inline `icon` property.

## [1.1.1-dev10] - 2026-05-11 - Standards: Near-Platinum Quality Scale Tracking

### Summary

Updated quality scale assessment records and incremented project structure documentation.

### Changed

- **IQS Platinum**: With icons.json and strict typing the IQS scale is now "near-platinum", with the major caveats that (i) IQS does not apply to custom components and (ii) several standards are N/A but still a very positive indicator.
- **Project Structure Document**: Updated the project structure document to v1.2.4.

## [1.1.1-dev9] - 2026-05-11 - UI and Icons: Dynamic and Range-Based Translation Icons

### Summary

Implemented dynamic state and range icons in icons.json and migrated entity platforms to translation keys.

### Changed

- **Removed Hardcoded Icons**: Refactored `sensor.py`, `binary_sensor.py`, and `switch.py` to remove redundant `icon="..."` arguments in favor of translation keys.
- **`README.md` Terminology Update**: Updated all documentation references from "Services" to modern Home Assistant **"Actions"** terminology; updated SMS service examples to use `action` blocks.
- **Documentation Enhancement**: Added specific tested firmware version `11.0.2.11(H1352SP2C00)` to the hardware compatibility section.
- **IQS Tracking Updated**: Updated `quality_scale.yaml` and family compliance matrix to reflect 100% completion of `strict-typing` (Platinum) and `icon-translations` (Gold).

### Fixed

- **Initial Icon Mapping Gaps**: Resolved missing icon definitions for `sms_storage_full`, `endc_restricted`, `current_connection_duration`, and `total_connection_time` identified during implementation validation.

## [1.1.1-dev8] - 2026-05-02 - Tooling and Configuration: Devcontainer Mount Consolidation and MyPy Overrides

### Summary

Consolidated devcontainer volume mounts into docker-compose and scoped MyPy checking for Home Assistant core.

### Changed

- **Devcontainer mount consolidation**: Moved `.notes` and `.shared` mounts from `devcontainer.json` to `docker-compose.yml` — mounts with absolute paths are unreliable in Docker Compose mode when declared in `devcontainer.json`; compose-file volumes are authoritative for the compose service.
- **HA core mounted for mypy**: Mounted HA core source (`C:/Local/Code/ha_core/core` → `/ha_core`) into the devcontainer via `docker-compose.yml` as read-only, so mypy can resolve HA type stubs without installing the full HA package.
- **`mypy_path` configured**: Added `mypy_path = "/ha_core"` to `[tool.mypy]` in `pyproject.toml` to point mypy at the mounted HA source.
- **mypy scoped to custom component**: Added `[[tool.mypy.overrides]]` for `homeassistant.*` with `ignore_errors = true` and `follow_imports = "silent"` to prevent mypy from checking and reporting errors from HA core files while still using them for type resolution.

### Fixed

- **10 `[type-arg]` strict mypy errors**: Replaced bare `dict` annotations with `dict[str, Any]` across `helpers.py` (3), `sensor.py` (2), `config_flow.py` (2), `__init__.py` (3).

## [1.1.1-dev7] - 2026-05-11 - Static Analysis: 33 Strict MyPy Errors and Platform Type Annotations

### Summary

Resolved 33 strict MyPy errors across 7 platform files after mounting core type stubs.

### Changed

- **HA Core stubs mounted in devcontainer**: Mounted HA core files into the devcontainer at `/ha_core` so mypy can resolve HA type stubs. This surfaced 33 previously hidden strict mypy errors that were blocked by missing type information. pro

### Fixed

- **33 Strict Mypy Errors Resolved**: All remaining strict mypy errors fixed across 7 files (`coordinator.py`, `switch.py`, `sensor.py`, `select.py`, `number.py`, `device_tracker.py`, `config_flow.py`). Key fixes: removed 3 redundant `cast()` calls and annotated `last_update_success_time` as `datetime | None` in `coordinator.py`; corrected `EntityCategory` import path to `homeassistant.const` (4 files); used `NumberMode.SLIDER` enum instead of string `"slider"` in `number.py`; corrected `ScannerEntity` import to `device_tracker.config_entry` and added `# type: ignore[misc]` for `@final device_info` override in `device_tracker.py`; replaced `FlowResult` with `ConfigFlowResult` return type, added null-safety asserts, changed parameter type to `Mapping[str, Any]`, and moved `callback` import to `homeassistant.core` in `config_flow.py`.

## [1.1.1-dev6] - 2026-05-11 - Static Analysis: Type Narrowing and Generic Annotation Fixes

### Summary

Resolved 21 MyPy type checking errors with function casts, return wrappers, and generic dict annotations.

### Changed

- **HA Core Mount for MyPy**: Added HA core files to Devcon as a mount to try to get the remaining mypy strict errors resolved.

### Fixed

- **11 Mypy Errors Resolved (batch 1)**: Fixed `no-untyped-call` in `api.py` by extracting fetcher list to a typed `list[tuple[str, Callable[[], Any]]]` variable; fixed 3× `no-any-return` in `coordinator.py` via `cast("dict[str, Any]", self.data)`; fixed `no-any-return` in `switch.py` via `bool()` wrapper, `device_tracker.py` via `str(ip)` wrapper, and `binary_sensor.py` via `str(value)` wrapper; fixed `untyped-decorator` in `config_flow.py` via typed `_ha_callback` alias; fixed 3× `no-any-return` in `__init__.py` via `cast` for `entry.runtime_data` and `bool()` for `unload_ok`.
- **10 Mypy Errors Resolved (batch 2)**: Fixed missing type arguments for bare `dict` annotations (`type-arg`) across `helpers.py` (3), `sensor.py` (2), `config_flow.py` (2), `__init__.py` (3) — added `[str, Any]` type parameters to all generic `dict` usages in function signatures.

## [1.1.1-dev5] - 2026-05-10 - Configuration: Config Schema Declaration and Duplicate Unique ID Cleanup

### Summary

Added config_entry_only schema to pass hassfest validation and removed duplicate sensor definitions.

### Fixed

- **`CONFIG_SCHEMA` hassfest warning**: Added `CONFIG_SCHEMA = cv.config_entry_only_config_schema(DOMAIN)` to `__init__.py`. Integrations that implement `async_setup` must declare one of `CONFIG_SCHEMA`, `PLATFORM_SCHEMA`, or `PLATFORM_SCHEMA_BASE`; using `config_entry_only_config_schema` is the correct choice for UI-only (config entry) integrations and surfaces a clear error if YAML setup is attempted.
- **Duplicate sensor unique ID errors**: Removed duplicate `month_upload` and `month_upload_gb` entries from `SENSOR_TYPES` in `sensor.py`. Both descriptors were defined twice identically, causing HA to log `"ID already exists — ignoring"` warnings at startup and silently drop those two sensors. Likely introduced via accidental copy-paste during the mypy fix session (dev4).

## [1.1.1-dev4] - 2026-05-10 - Static Analysis: 71 MyPy Type Annotation Corrections

### Summary

Resolved 71 MyPy type errors across 11 source files and typed asynchronous tasks.

### Fixed

- **71 Mypy Errors Resolved**: Comprehensive type annotation fixes across 11 source files (`api.py`, `config_flow.py`, `sensor.py`, `switch.py`, `number.py`, `select.py`, `helpers.py`, `coordinator.py`, `device_tracker.py`, `button.py`, `binary_sensor.py`). Key fixes: added missing parameter/return type annotations; narrowed `Client | None` union throughout `api.py` using assertion-driven pattern; corrected `set_net_mode` keyword arguments to match library API (`lteband`/`networkband`/`networkmode`); typed `_refresh_task` as `asyncio.Task[None] | None` to resolve unreachable code in `number.py`; added `or 0` guard for `_safe_int` division in `month_download_gb`/`month_upload_gb` sensors.

## [1.1.1-dev3] - 2026-05-10 - CI Workflows: Shared Reusable Validation Workflow Deployment

### Summary

Deployed reusable shared GitHub Actions validation workflow and optimized pre-commit and VS Code tasks.

### Changed — dev tooling

- **Shared Reusable CI Workflow**: Created `PlayFaster/.github` organization repo containing a parameterized reusable workflow (`validate.yaml`, named "Validate (Shared)"). All 8 validation jobs (`hassfest`, `hacs_val`, `py_val`, `test_val`, `file_val`, `codespell`, `zizmor`, `mypy_val`) now live in the shared repo and are called by each integration via a thin caller. Changes to validation logic propagate to all 4 projects on the next CI run without per-project edits.
- **Thin Caller Workflow**: Replaced the 270-line inline `.github/workflows/validate.yaml` with a ~30-line caller that delegates to the shared workflow via `uses: PlayFaster/.github/.github/workflows/validate.yaml@main`. Permissions correctly scoped: `contents: read` at workflow level, `contents: write` and `pull-requests: write` at job level (required by `test_val` for coverage badge and PR comments).
- **Shared Workflow Concurrency**: Reusable workflow uses `${{ github.workflow }}-${{ github.ref }}-${{ github.repository }}` as its concurrency group, preventing cross-repo cancellation when multiple integrations trigger simultaneously.
- **Shared Workflow Dependabot**: Added `dependabot.yml` to `PlayFaster/.github` tracking the `github-actions` ecosystem weekly, keeping SHA pins in the shared workflow current.
- **Pre-commit: Suppress Inapplicable Hooks**: Added `stages: [manual]` to the `no-commit-to-branch` hook — direct commits to `main`/`dev` are the working pattern for this project, so the hook is retained for explicit use but removed from the default commit flow. Added `exclude: \.yamllint$` to the `yamllint` hook to prevent it from linting its own config file (which lacks `---` and uses CRLF).
- **VS Code Tasks**: Added `Zizmor: Fix (Safe Auto-Fix)` task (`zizmor --fix .github/`) for applying zizmor's safe auto-fixes on demand. Added `Pre-commit: Autoupdate Hooks` task (`pre-commit autoupdate`) for updating all hook `rev:` pins to their latest releases. Neither task is wired into `Fix All` or `Validate All`.

## [1.1.1-dev1] - 2026-05-07 - Documentation: README Description Alignment

### Summary

Aligned README repository header and summary with GitHub project description.

### Changed

- **Readme**: Changed the top level info in readme to line up with GitHub description.

## [1.1.0] - 2026-05-07 - Release: MAC-Based Unique IDs and Code Cleanup

### Summary

Migrated config entry unique ID generation from IP address to stable MAC address and cleaned codebase.

### Changed

- **Under the Hood**: Significant code clean-up.
- **Unique ID via MAC**: Changed to have the Unique IDs generated from MAC not IP.
- **Automation Examples**: Updated the automation examples.

## [1.1.0-rc2] - 2026-05-07 - Documentation: Modern Action Syntax in Automations

### Summary

Updated README automation examples to modern Home Assistant action syntax.

### Changed

- **Automation Examples**: Updated the automation examples, modern syntax (action vs service).

## [1.1.0-rc1] - 2026-05-07 - Quality Scale: Linting, Unit Tests, and Quality Scale Format

### Summary

Fixed code formatting, added pytest unit tests, and corrected quality_scale.yaml structure.

### Changed

- **Linting**: Fixed some linting and formatting issues.
- **Tests**: Added pytests, improved coverage.
- **IQS**: Corrected format of quality_scale.yaml.

## [1.1.0-dev2] - 2026-05-07 - Test Suite: Diagnostics Platform Test Coverage

### Summary

Added dedicated test suite for diagnostics data scrubbing.

### Changed

- **Test Coverage**: Improved test coverage including new test file for diagnostics.py.

## [1.1.0-dev1] - 2026-05-07 - Architecture: Entry ID Service Targeting and MAC Unique ID

### Summary

Renamed device_id parameter to entry_id across SMS services and migrated unique ID to hardware MAC.

### Changed

- **Service Parameter Rename — `device_id` → `entry_id`**: Renamed the router selector field in all 4 SMS service schemas (`send_sms`, `delete_sms`, `delete_all_sms`, `get_sms_list`) to accurately reflect that it accepts a config entry ID, not a HA device registry ID. Updated `services.yaml`, `__init__.py` schemas and `_get_coordinator()`, and `tests/test_init.py`.
- **SMS Event Payload**: Renamed `device_id` → `entry_id` in the `huawei_router_5g_sms_received` event payload for consistency with the service rename.
- **MAC-Based Config Entry Unique ID**: `async_set_unique_id` in `config_flow.py` now uses the router MAC address (with host URL fallback) instead of the host URL, ensuring a stable unique ID that survives IP address changes. MAC is normalized to lowercase colon/dash-stripped format at `_validate_credentials()` return time before being stored in `entry.data`.

### Added

- **Deferred Review Note**: Created `.notes/code_review/code_review_20260507_deferred.md` documenting the M9 (Config Entry → DeviceRegistry) deferral — issue, boot-sequence complexity, and recommended implementation path if revisited.

## [1.0.3-dev3] - 2026-05-07 - Stability and Compatibility: Python 3.14 Syntax and Eleven Code-Review Fixes

### Summary

Fixed Python 3.14 syntax compatibility and addressed 11 code review findings across device tracking, SMS, and reboot handling.

### Fixed

- **Python 3.14 Syntax Compatibility**: Replaced 6 bare-tuple `except A, B:` clauses (SyntaxWarning in Python 3.14) with `except (A, B):` across `helpers.py`, `sensor.py`, and `device_tracker.py`.
- **Ghost Device Tracker Bug**: Fixed `is_connected` in `device_tracker.py` incorrectly treating hosts with a missing `Active` field as connected.
- **Device Tracker Listener Leak**: Wrapped coordinator listener registration in `entry.async_on_unload()` to ensure cleanup on integration removal.
- **SMS Box Selection Logic**: Fixed operator precedence bug (`or 0 > 0`) in `api.py` that made the LocalInbox count check always evaluate to `False`.
- **Reboot Session Cleanup**: Added `self._reset_client()` after a successful reboot so the stale connection is not reused after the router restarts.
- **Guest WiFi API Guard**: Wrapped the `_session.post_set()` call in `set_guest_wifi` with an `AttributeError` catch to surface a clean error if `huawei_lte_api` internals change.
- **Debounce Task Leak**: Added `async_will_remove_from_hass` to `HuaweiPollingInterval` in `number.py` to cancel any pending refresh task on entity removal.
- **SMS Service ValueError**: Moved `BoxTypeEnum()` conversion inside the try-except in `async_get_sms_list` so invalid `box_type` values raise a clean `HomeAssistantError`.
- **Reauth None Guard**: Added a None check in `async_step_reauth` to abort cleanly if the config entry cannot be found.
- **Diagnostics MAC Redaction**: Added `"mac"` to `TO_REDACT` in `diagnostics.py` so the router MAC is redacted from diagnostic data dumps.
- **Timestamp Truncation**: Fixed `_get_timestamp` in `sensor.py` to truncate seconds/microseconds from the result timestamp rather than rounding the duration.

### Changed

- **SMS Message Helper**: Extracted `_get_messages()` in `sensor.py` to deduplicate `parse_sms_list` calls across `native_value` and `extra_state_attributes` of the `last_sms` sensor.
- **Button Device Info**: Replaced a duplicated `device_info` property in `button.py` with the shared `build_device_info` helper.

## [1.0.3-dev2] - 2026-05-07 - Integration Quality: Diagnostics, Reconfiguration, and Repairs

### Summary

Implemented diagnostics dumping, reauth/reconfig flows, and Home Assistant Repairs issue integration.

### Added

- **IQS Gold Elevation**: Implemented Diagnostics, Reauthentication, Reconfiguration, and Repair Issues to achieve Gold status.
- **Diagnostics Support**: Created `diagnostics.py` to provide sanitized data dumps for troubleshooting.
- **Repair System**: Integrated `issue_registry` to surface persistent authentication and transient connection issues in the HA Repairs dashboard.

### Changed

- **Config Flow Overhaul**: Added support for UI-based reauthentication and reconfiguration (changing host/credentials without re-setup).
- **Resilience Logic**: Coordinator now raises `ConfigEntryAuthFailed` for persistent authentication errors to trigger the reauth flow.
- **Documentation**: Added "Removal" section to README and established `ha_quality_standard.md` as the master quality reference.

### Fixed

- **Import Error**: Resolved `AttributeError` for `Platform.DIAGNOSTICS` during integration setup.

## [1.0.3-dev1] - 2026-05-07 - Standards: Quality Scale Tracking Baseline

### Summary

Added quality_scale.yaml to track Home Assistant Integration Quality Scale standards.

### Added

- **Quality Scale**: Added quality_scale.yaml into project folder to track compliance to Home Assistant Integration Quality Scale (IQS). As a custom component full compliance is not possible but this is a good mechanism to ensure alignment with Home Assistant best practice.

## [1.0.2] - 2026-05-05 - Release: SMS Management Suite, WiFi Sub-Device, and Client Sensors

### Summary

Added SMS management services, grouped WiFi entities under a dedicated sub-device, and added wired/wireless client sensors.

### Added

- **SMS Management**: Improved SMS management significantly with services to list all, delete all and delete individual SMS messages.
- **WiFi Sub-Device**: Moved all WiFi related entities into a WiFi sub-device.
- **Wired Device Count**: Added sensors to track the number of wired and total (wired plus wifi) active clients.
- **WiFi Single SSID Mode**: Added a sensor to track the status of single SSID mode (2.4GHz and 5GHz WiFi using the same SSID - "5GHz Preferred").
- **5G ENDC Active**: Added sensor to track the status of ENDC connectivity.
- **5G Signal Bars**: Added a sensor for 5G signal bars, in addition to the existing Signal Bars. These are both as-reported by the router, not calculated.

### Changed

- **Readme**: Added clarifying info to readme file, and several example automations.
- **Test Coverage**: Internal test coverage improved to > 95%.

### Fixed

- **WiFi Status**: Fixed an issue where 2.4GHz and 5GHz WiFi status sensors did not always report correct status.
- **Guest WiFi Toggle**: Fixed an issue where the Guest WiFi Network toggle switch did not always work.

## [1.0.2-dev4] - 2026-05-05 - Device Organization: WiFi Sub-Device and H165-383 Hardware Fixes

### Summary

Created dedicated WiFi sub-device, resolved H165-383 API format errors, and added client count sensors.

### Added

- **WiFi Sub-Device**: Created a dedicated 'WiFi' sub-device to group all wireless networking entities, improving UI organization and logical separation from core system metrics.
- **Critical Fixes for H165-383**:
  - Fixed **Request Format Error (100005)** by implementing a "Full Payload" POST strategy that preserves `DbhoEnable` and other mandatory fields during Wi-Fi updates.
  - Fixed **AttributeError** in Single SSID toggle by correctly targeting the internal session object and correcting fallback method names.
- **Enhanced Client Connectivity Sensors**:
  - `total_connected`: Sum of all active LAN and WLAN clients.
  - `wired_connected`: Calculated as Total Active minus Wireless Active clients.
- **5G Signal Bars**: Added a dedicated `signal_bars_nr` sensor to track 5G signal quality separately from LTE.
- **WiFi User Capacity**: Added `wifi_capacity` sensor to report the maximum supported wireless users for the hardware.
- **Dynamic Radio Discovery**: Implemented `find_ssid_by_path` helper to automatically map 2.4GHz and 5GHz radios using firmware "ID paths" (e.g., `Radio.1.Ssid.1`). This eliminates the "Index 5 bug" on H165-383 models where radio indices shifted between firmware versions.
- **Organization Test Suite**: Created `tests/test_organization.py` to verify sub-device grouping, entity categories, and naming conventions across all platforms.

### Changed

- **Entity Naming Refinement**:
  - Renamed **5G Active** to **5G ENDC Active** for technical accuracy (E-UTRA New Radio Dual Connectivity).
  - Stripped "WiFi" and "Wi-Fi" prefixes from all entities within the WiFi sub-device to prevent redundant labeling (e.g., "WiFi Status" becomes "Status" under the WiFi sub-device).
  - Stripped redundant "Wi-Fi" from the **Guest Network** switch.
- **Category Optimization**:
  - Promoted **WiFi Connected** (`wifi_users`) from Diagnostic to the main **Sensor** category (grouped under Clients).
  - Promoted **Last Updated** from Diagnostic to the main **Sensor** category for immediate data-freshness visibility.
  - Moved **Total Uptime** (`total_connection_timestamp`) from Sensor to **Diagnostic**, prioritizing it for long-term troubleshooting rather than daily monitoring.
- **Sub-Device Grouping**:
  - Moved `wifi_status`, `wifi24g_status`, `wifi5g_status`, `single_ssid_mode`, `wifi_capacity`, and `wifi_guest_network` to the new **WiFi** sub-device.
  - Consolidated client tracking entities under the **Clients** sub-device.
- **Metadata Refinement**: Removed `measurement` state class from **WiFi User Capacity** as it is a static hardware capability, preventing unnecessary long-term statistics tracking.

### Fixed

- **H165-383 WiFi Stability**: Resolved "Guest WiFi always off" bug on modern firmware by implementing a "Full List POST" strategy in `set_guest_wifi`, ensuring all SSID indices are maintained during single-SSID updates.
- **API Error Suppression**: Downgraded Error 100002 (Not Supported) to `DEBUG` level for 5G/LTE status checks, preventing log spam on older router models that don't support modern EN-DC metrics.
- **ConfigEntry Attribute Assignment**: Fixed `AttributeError` in tests caused by direct assignment to `ConfigEntry.options`, migrating to `MockConfigEntry` initialization standard.

---

## [1.0.2-dev3] - 2026-05-04 - Actions and Concurrency: SMS Service Expansion and API Lock

### Summary

Added SMS deletion and retrieval services with response support and serialized API calls behind asyncio lock.

### Added

- **Expanded SMS Service Suite**: Implemented three new services and enhanced one existing service:
  - `delete_sms`: Deletes a specific message by its storage index.
  - `delete_all_sms`: Performs bulk deletion with a `keep_last` safety parameter to maintain minimal history.
  - `get_sms_list`: Provides a full inbox dump with **Service Response** support, enabling automated ingestion of SMS content.
  - `send_sms`: Upgraded to support targeting multiple recipients and specific `device_id` identifiers.
- **Dedicated `__init__.py` Test Suite**: Created `tests/test_init.py` to target service registration, handler routing, and error propagation, achieving high coverage for the integration lifecycle.

### Changed

- **Timestamp-Based SMS Tracking**: Replaced the brittle "Index-based" detection logic with a robust timestamp-based system. The coordinator now uses a combination of message `date` and a `{index}_{date}` hash set to identify new messages, effectively eliminating the "Slot Reuse" bug where messages in recycled slots were previously ignored.
- **API Concurrency Locking**: Integrated an `asyncio.Lock` into the `HuaweiRouter5GAPI` class. All router communications are now serialized, preventing the session crashes and "Busy" errors caused by simultaneous polling and service execution.
- **Modernized Service Handlers**: Refactored service registration from lambdas to explicit `async def` wrappers. This resolved a critical bug where `get_sms_list` returned an unawaited coroutine instead of the expected data dictionary.
- **Enhanced Polling Parameters**: Re-enabled `SortTypeEnum.DATE` and `unread_preferred=True` in the SMS poll cycle. Serialization via the new API lock ensures these advanced parameters are now accepted by the router firmware without triggering system errors.
- **Test Coverage Recovery**: Restored overall project coverage to **95%** after the introduction of complex async logic. Updated `tests/test_api.py` and `tests/test_coverage_ext.py` to match the new lock-protected API structure and verified all 285 tests passing in the devcontainer.

### Fixed

- **SMS Deletion Argument Bug**: Resolved a `TypeError` in the `delete_sms` service caused by using the incorrect keyword argument (`index` instead of `sms_id`). This fix also restores functionality to the `delete_all_sms` service.
- **Network Mode Argument Order**: Corrected the argument order in `set_net_mode` and migrated to keyword arguments (`lte_band`, `network_band`, `network_mode`) to ensure compatibility with the `huawei-lte-api` library's expectations.
- **Robustness in Tests**: Updated the API test suite to verify correct keyword arguments for SMS and network mode operations, preventing future regressions of library-specific signatures.

---

## [1.0.2-dev1] - 2026-05-04 - Test Suite: 99.8% Comprehensive Statement Coverage

### Summary

Expanded unit tests across all seven platforms and coordinator logic to reach 99.8% code coverage.

### Changed

- **100% Test Coverage for `api.py`**: Achieved full coverage (143 lines) by implementing 41 tests covering edge-case ResponseErrorException paths, generic SMS list fetch failures, and verified execution of all async setter closures.
- **100% Test Coverage for `switch.py`**: Achieved full coverage (106 lines) by implementing 23 tests covering missing API data keys, exception handling for mobile/guest toggles, and Guest WiFi deactivation logic.
- **100% Test Coverage for `binary_sensor.py`**: Achieved full coverage (119 lines) by consolidating external tests and implementing missing scenarios for WiFi status, mobile connection, and null-data edge cases.
- **100% Test Coverage for `sensor.py`**: Achieved full coverage of the main sensor platform (120 lines) by implementing 46 comprehensive tests.
- **98% Test Coverage for `device_tracker.py`**: Added 8 tests for dynamic listener discovery and malformed host-data resilience, reaching near-total coverage.
- **Consolidated Binary Sensor Test Suite**: Merged `test_binary_sensor_ext.py` into the primary `test_binary_sensor.py` for better maintainability and unified validation.
- **Improved Sensor Resilience Testing**: Verified IPv6 formatting safeguards, negative duration guards for connection sensors, and 5G band extraction fallbacks.
- **SMS Metadata & Attribute Verification**: Added exhaustive tests for the `last_sms` sensor and the detailed attribute breakdown in `sms_total`, ensuring coverage for all logical branches including missing or malformed coordinator data.
- **100% Test Coverage for `coordinator.py`**: Achieved full coverage (92 lines) by implementing targeted tests for communication restoration logging, SMS debug output, and the end-to-end SMS event-firing logic. Verified that the first fetch sets the baseline index without firing events, while subsequent fetches correctly dispatch `huawei_router_5g_sms_received` events for new messages only.
- **100% Test Coverage for `__init__.py`**: Reached full coverage (62 lines) by implementing success-path and failure-path verification for background initialization tasks, ensuring the integration remains responsive during boot while handling API login failures gracefully.
- **100% Test Coverage for `select.py`**: Achieved full coverage (38 lines) by adding tests for the `device_info` property and error handling in `async_select_option`, verifying that API failures are correctly captured and logged.
- **Testing Infrastructure Enhancement**: Implemented a `mock_report_usage` fixture in new test suites to bypass Home Assistant's internal `Frame helper not set up` runtime errors during standalone coordinator and platform testing.
- **Project-wide Coverage Milestone**: Increased total project test coverage to **99.8%**.

---

## [1.0.1] - 2026-05-03 - Release: Helper Suite Test Coverage and Signal Parsing

### Summary

Achieved 100% test coverage for helper module, supported complex signal string parsing, and stabilized device registry logic.

### Added

- **100% Test Coverage for `helpers.py`**: Achieved full coverage of the shared helpers module by adding 38 comprehensive test cases to `test_helpers.py`.
- **Complex Signal Parsing Tests**: Verified that multi-carrier and technical strings (e.g., `DL:500 UL:18500`) are correctly handled by the `_parse_complex_int` and `_parse_complex_float` logic.
- **SMS Hardware Variation Tests**: Implemented test scenarios for diverse router SMS behaviors, including metadata-offset lists, single-message dictionaries, and malformed container types.
- **Device Registry Logic Verification**: Added tests for `build_device_info` to ensure stable entity identification using both MAC and host-based fallbacks.

### Changed

- **Project-wide Test Coverage Milestone**: Successfully increased total project test coverage to **90%**.

### Fixed

- **Linting Compliance**: Resolved all `E501` (Line too long) issues in `test_helpers.py` comments to maintain 100% ruff compliance in the test suite.

---

## [1.0.1-rc5] - 2026-05-03 - Signal Diagnostics: Guard Bands on Frequency and Bandwidth Sensors

### Summary

Added 3GPP standards-based maximum limits to frequency and bandwidth sensors and resolved translation gaps.

### Added

- **Guard bands on all 8 frequency/bandwidth sensors**: Added `max_limit` to complete the guard band coverage (all 8 already had `min_limit=0`). Limits are grounded in 3GPP standards:
  - `lte_uplink_frequency` / `lte_downlink_frequency`: `max_limit=3800` MHz — highest deployed mobile LTE band (B42/B43).
  - `lte_uplink_bandwidth` / `lte_downlink_bandwidth`: `max_limit=20` MHz — definitive 3GPP LTE maximum channel bandwidth per carrier.
  - `5g_uplink_frequency` / `5g_downlink_frequency`: `max_limit=7125` MHz — exact 3GPP FR1 upper boundary. FR2/mmWave not applicable to this hardware.
  - `5g_uplink_bandwidth` / `5g_downlink_bandwidth`: `max_limit=100` MHz — 3GPP FR1 maximum NR channel bandwidth per carrier.

### Fixed

- **Translation gap — 4 sensor keys missing from `strings.json`**: `primary_ipv6_dns`, `secondary_ipv6_dns`, `5g_uplink_frequency`, and `5g_downlink_frequency` were present in `en.json` but absent from `strings.json`. Added in positionally correct locations (IPv6 DNS keys after `secondary_dns`; 5G frequency keys after `lte_downlink_bandwidth`).

### Changed

- **`bandwidth_issue.md` fully rewritten**: The `.notes/bandwidth_issue.md` reference document was superseded — it encoded the original pre-fix understanding (wrong divisors, wrong field assignments, inverted warnings) and had never been updated after the bugs were corrected. Replaced with accurate field-to-sensor mapping table, correct helper function descriptions with raw-value examples, field-confusion history explaining the original bugs, the finalized guard band table, and observed live values from the H165-383.

---

## [1.0.1-rc4] - 2026-05-03 - Documentation: Comprehensive Entity Manifest and Unit Synchronization

### Summary

Synchronized documentation tables and entity counts across 106+ sensors with ground truth data.

### Changed

- **Project Documentation Sync**: Conducted a full audit of all 106+ entities against the Home Assistant ground truth JSON.
- **Master Manifest Alignment**: Synchronized `docs/huawei_5g_all_sensors.md` with current implementation keys (e.g., legacy `nr_` prefix migrated to `5g_`), standardized names, and corrected categories. Added missing entries for **IPv6 DNS Servers** and the **Network Mode** sensor.
- **README Updates**: Updated `README.md` to reflect the current entity count (106+) and replaced the outdated "5G NR active" binary sensor with the overhauled **"Best Connection"** sensor in the "What You Get" table.
- **Guard Band & Dev Journal Sync**: Aligned `docs/value_min_max.md` and `docs/DEVELOPMENT.md` with finalized sensor names and documented the recent architectural shifts from dev18 to dev22.
- **Unit Source-of-Truth**: Re-confirmed and standardized documentation to use base units (Seconds, Bytes, B/s) as the authoritative source-of-truth, ensuring alignment with device output regardless of Home Assistant UI auto-scaling.

---

## [1.0.1-rc3] - 2026-05-03 - CI Configuration: Missing Dependencies and Coverage Scope Correction

### Summary

Added missing library requirements to test environment and corrected coverage directory arguments.

### Fixed

- **CI Validation Failure**: Resolved `ModuleNotFoundError: No module named 'huawei_lte_api'` in GitHub Actions by adding `huawei-lte-api` and `url-normalize` to `.validate/requirements_test.txt`.
- **CI Coverage Path**: Corrected the `--cov` flag in `.github/workflows/validate.yaml` to point to `custom_components/huawei_router_5g` (previously incorrectly pointing to a `zte` directory), ensuring valid coverage reports in CI.

---

## [1.0.1-dev22] - 2026-05-03 - Sensor Engine: IPv6 DNS and 5G Frequency Sensors

### Summary

Added IPv6 DNS and 5G carrier frequency diagnostic sensors and resolved unit selector configuration.

### Added

- **Primary/Secondary IPv6 DNS sensors**: New diagnostic sensors (`primary_ipv6_dns`, `secondary_ipv6_dns`) reading `PrimaryIPv6Dns`/`SecondaryIPv6Dns` from the `monitoring_status` API response. Mirrors the existing IPv4 DNS pair and fills a gap identified against the HA core Huawei LTE project.
- **5G Uplink/Downlink Frequency sensors**: Added `5g_uplink_frequency` and `5g_downlink_frequency` diagnostic sensors reading the `ulfrequency`/`dlfrequency` API fields (raw kHz, scaled ÷1000 via `format_khz_to_mhz`). Renamed from the generic `uplink_frequency`/`downlink_frequency` introduced in dev18 to make the 5G scope explicit and consistent with the naming convention used throughout this project.

### Fixed

- **"Unit of Measurement" selector absent on all 8 frequency/bandwidth sensors**: The `device_class=FREQUENCY` HA entity property pages showed no unit selector, preventing users from switching between MHz/kHz/GHz display units. Root cause: all 8 sensors had `state_class=SensorStateClass.MEASUREMENT` set, routing them through HA's long-term statistics path, which does not surface the unit selector

  > **Correction, 2026-08-26.** The fix held; the stated root cause did not. The unit selector is controlled by the `device_class`, not by `state_class` — verified against `homeassistant/components/sensor/websocket_api.py`. See `AGENTS.md` and chore `C-012`.

- **Preferred Network Mode sensor icon invalid**: `preferred_network_mode` was using `mdi:settings-transfer`, which does not resolve in current Material Design Icons. Replaced with `mdi:tune`.

### Changed

- **`format_bw_mhz` renamed to `format_khz_to_mhz`**: Helper function renamed to accurately reflect its sole purpose — scaling kHz carrier-frequency fields to MHz (÷1000). The original name was inherited from an earlier implementation where it was also (incorrectly) used for bandwidth fields; after that was corrected in dev18 the name became misleading.

---

## [1.0.1-dev21] - 2026-05-03 - Test Suite: Async Test Warnings and Context Manager Cleanup

### Summary

Resolved unawaited coroutine runtime warnings and simplified nested test context managers.

### Fixed

- **Test Suite Reliability**: Resolved `RuntimeWarning` for unawaited coroutines in setup tests by explicitly closing or awaiting background initialization tasks in `test_init.py`.
- **Linting Compliance**: Resolved all manual `ruff` errors (`SIM117`) in `tests/test_api.py` by combining nested `with` statements for `patch` and `pytest.raises`.

### Changed

- **Test Coverage Expansion**: Verified 220/220 tests passing with zero warnings and 100% clean linting in the Docker devcontainer environment.

---

## [1.0.1-dev19] - 2026-05-03 - Diagnostics: Three-Stage Best Connection Gate and Default Entities

### Summary

Overhauled Best Connection sensor using 3-stage quality gate algorithm and enabled 11 diagnostic entities.

### Added

- **Best Connection logic document**: Created `docs/best_connection_logic.md` as a detailed reference for the 3-stage quality gate algorithm, threshold rationale, idle-stability analysis, and H165-383-specific API field behavior.

### Changed

- **Best Connection sensor overhauled**: Renamed from "5G NR Active" to "Best Connection". Replaced the simple NR active stub (checking `sc_band`/`nrrsrp` presence) with a 3-stage quality gate. All three stages must pass for the sensor to report ON:
  - **Stage 1 — NR band assignment**: `(N` present in composite `band` string (e.g. `(N28)`). Replaces `network_type` check, which reports `"LTE"` even in active NSA mode on the H165-383, and replaces `sc_band`, which is always null on this firmware.
  - **Stage 2 — LTE anchor health**: `rsrp > -100` OR `sinr > 15` OR `rsrq > -12`. RSRQ is load-bearing on real hardware: observed RSRP (-103) and SINR (13) both fail their thresholds on a healthy 4-bar connection; RSRQ (-9) passes.
  - **Stage 3 — 5G leg health**: `nr_rsrp > -105` OR `nr_sinr > 10` OR `nr_rsrq > -12` OR `5g_cqi >= 7` OR `bler < 10%`.
  - Promoted from `EntityCategory.DIAGNOSTIC` to primary entity (no category) — visible in the main entity list and usable in dashboards and automations.
- **Enabled by default — 11 entities** previously disabled without data on the H165-383 but confirmed populated:
  - *System timestamps*: Uptime, Connection Uptime, Total Uptime.
  - *Signal diagnostics*: LTE Transmit Power, LTE Uplink MCS, LTE Downlink MCS, LTE EARFCN, 5G Uplink MCS, 5G Downlink MCS, 5G Transmit Power.
  - *Binary sensor*: LTE Carrier Aggregation.

---

## [1.0.1-dev18] - 2026-05-03 - Signal Diagnostics: LTE Frequency Scaling and Bandwidth Parsing Corrections

### Summary

Corrected carrier frequency divisor factors and extracted bandwidth from dedicated API fields.

### Added

- **LTE Uplink/Downlink Frequency (Secondary) sensors**: New diagnostic sensors (`uplink_frequency`, `downlink_frequency`) reading the `ulfrequency`/`dlfrequency` API fields (raw kHz, scaled ÷1000 to MHz). These expose the same carrier frequency as the primary sensors via a different API path, useful for cross-validation.

### Fixed

- **LTE Frequency sensors 10× too low**: `LTE Uplink Frequency` and `LTE Downlink Frequency` were reporting 197 MHz / 216 MHz instead of the correct ~1970 MHz / ~2160 MHz. Root cause: the `lteulfreq`/`ltedlfreq` fields are in 10ths of MHz; the `format_freq_mhz` helper was dividing by 100 instead of 10.
- **LTE Bandwidth sensors reporting frequency instead of bandwidth**: `LTE Uplink Bandwidth` and `LTE Downlink Bandwidth` were showing ~1970 MHz / ~2160 MHz instead of the correct 20 MHz. Root cause: sensors were reading the `ulfrequency`/`dlfrequency` fields (carrier frequency in kHz) rather than the correct `ulbandwidth`/`dlbandwidth` fields (channel width in MHz, no scaling required).
- **LTE Carrier Aggregation always "unknown"**: The `lte_ca` API field returns null on the H165-383. Sensor now derives CA status from the composite `band` string by detecting `+` separators between carrier entries.
- **5G NR Band always "unknown"**: The `sc_band` API field returns null on the H165-383. Sensor now parses the NR band label (e.g., `N28`) from the `(NXX)` segment in the composite `band` string.

### Changed

- **LTE Carrier Aggregation converted to binary sensor**: Moved `lte_ca` from a string-valued sensor ("enabled"/"disabled") to a proper `binary_sensor` (ON/OFF). The underlying value is inherently boolean (`"+" in band`), and a binary sensor is the correct HA platform for this. Remains disabled by default and in the Diagnostic category.
- **Max Download Rate / Max Upload Rate disabled by default**: These sensors are permanently "unknown" on the H165-383 as the firmware does not populate `MaxDownloadRate`/`MaxUploadRate` in the traffic statistics response. Disabled by default to avoid persistent unknown entities in the UI.

---

## [1.0.1-dev16] - 2026-05-03 - Signal Diagnostics: Multi-Valued String Metric Parsing

### Summary

Added robust parsing for complex multi-carrier signal strings and relaxed limits on composite diagnostic metrics.

### Added

- **Complex Signal Metric Support**: Implemented robust parsing for technical diagnostic sensors that frequently return multi-valued strings (e.g., multi-carrier MCS or per-channel Transmit Power).
  - New `_parse_complex_int` and `_parse_complex_float` helpers preserve the full raw string when complexity (colons or spaces) is detected, preventing "Unknown" states.
  - Impacted entities: LTE/5G Downlink MCS, Uplink MCS, EARFCN, and Transmit Power.

### Changed

- **Guard Band Optimization**: Removed `min_limit` and `max_limit` constraints from 8 technical diagnostic sensors to ensure multi-carrier strings are not accidentally filtered or "partial-parsed" by the numeric validation engine.

### Fixed

- **LTE Carrier Aggregation Logic**: Corrected the `lte_ca` sensor to properly return `None` (Unavailable) when data is missing from the API response, rather than defaulting to "disabled".

---

## [1.0.1-dev15] - 2026-05-03 - SMS Management: Dynamic Box Selection and Entity Namespace Optimization

### Summary

Implemented automatic SMS storage target detection and stripped redundant entity prefixes in SMS sub-device.

### Added

- **Dynamic SMS Box Selection**: Integration now automatically detects whether messages are stored in the Device Inbox or SIM Inbox by checking `sms_count` results before fetching the list. This ensures "Last Msg" works regardless of storage configuration.
- **Aggregate SMS Sensor**: Created `Total Msg` as a primary sensor that sums all messages across both Device and SIM storage.
- **SMS Entity Renaming Refactor**:
  - Removed redundant "SMS" prefix from all entities within the SMS sub-device to fix double-naming in the UI.
  - Standardized labels: `Unread Msg`, `Total Msg`, `Last Msg`, and simplified location-specific labels (e.g., `Total (SIM)`).
- **Corrected SMS Quantity Sensors**: Fixed invalid API keys for individual storage sensors (e.g., `LocalInbox` -> `LocalUnread` + `LocalRead`), resolving "Unknown" states for technical counters.

### Changed

- **SMS Category Optimization**:
  - Renamed **New Msg** -> **In Process** and moved to **Diagnostic** to reflect its transient notification state.
  - Moved **Total (Device)** and **Total (SIM)** to the **Diagnostic** category.
- **API Call Simplification**: Stripped non-essential parameters from `get_sms_list` (sort, order, preference) to ensure compatibility with modern 5G firmware that rejected extended XML payloads.
- **Library Compatibility**: Migrated to `BoxTypeEnum` for box selection to resolve attribute errors in recent `huawei-lte-api` versions.
- **Diagnostic Visibility**: Promoted SMS list fetch failures to the `WARNING` level with explicit error reporting.

---

## [1.0.1-dev14] - 2026-05-03 - Architecture: Runtime Data Migration and Singleton Action Registration

### Summary

Migrated entry state to entry.runtime_data and registered domain-level SMS services.

### Added

- **Explicit Reconnection Logging**: Coordinator now logs an `INFO` message when communication is restored after one or more failed fetches, improving visibility into network recovery.
- **Modern Data Management**: Migrated integration to use `entry.runtime_data` for coordinator storage, replacing the legacy `hass.data[DOMAIN]` pattern.
- **Domain-Level Service Registration**: Refactored `send_sms` service registration to `async_setup` (domain-level) rather than `async_setup_entry` (instance-level) to ensure singleton registration across multiple router entries.

### Changed

- **Parallel Update Optimization**: Added `PARALLEL_UPDATES = 0` to all platform files to indicate update coordination is handled by the coordinator.
- **Service Error Handling**: Updated `send_sms` to raise `HomeAssistantError` with descriptive feedback on failure, allowing automations to respond to errors.
- **Test Infrastructure Refactor**: Updated entire test suite to support `runtime_data` and verified 186/186 passing states.

---

## [1.0.1-dev13] - 2026-05-02 - Localization: Full Translation Coverage and Dynamic Translation Keys

### Summary

Migrated all entity platforms from hardcoded names to translation keys matching IQS Gold standards.

### Added

- **Full Translation Coverage (Option C)**:
  - Expanded `strings.json` and `en.json` to include 100% of the integration's entities (101 total).
  - Achieved compatibility with IQS Gold-tier naming standards.

### Changed

- **Entity Naming Refactor**:
  - Removed all hardcoded `name` parameters from `sensor.py`, `binary_sensor.py`, `select.py`, and `switch.py`.
  - Implemented `translation_key` across all platforms to enable native Home Assistant translation and dynamic naming.
  - Standardized `sms_total` as "SMS Total (Device)" in translations.

---

## [1.0.1-dev12] - 2026-05-02 - Entity Hierarchy: Signal and SMS Category Optimization

### Summary

Promoted Signal Bars and CQI to primary sensor category and relocated granular SMS storage metrics to diagnostics.

### Changed

- **Signal UI Refinement**:
  - Renamed **LTE CQI 0** -> **LTE CQI** and promoted it to the main **Sensor** category (from Diagnostic) with `state_class: measurement` to match 5G CQI visibility.
  - Promoted **Signal Bars** to the main **Sensor** category, ensuring the most human-readable signal metric is visible by default.
- **SMS Entity Hygiene**:
  - Moved 12 granular SMS storage metrics (Unread/Inbox/Capacity for Device and SIM) to the **Diagnostic** category to reduce entity fatigue.
  - Kept primary actionable metrics (**SMS Unread**, **SMS New**, **SMS Total**, **Last SMS**) in the main entity list.

---

## [1.0.1-dev10] - 2026-05-02 - Test Infrastructure: Windows Environment Event Loop Compatibility

### Summary

Configured WindowsSelectorEventLoopPolicy in test suite and standardized API exception fixtures.

### Changed

- **Test Suite Resilience**: Implemented a comprehensive fix for Windows-based test environments.
  - Switched to `WindowsSelectorEventLoopPolicy` in `conftest.py` to avoid `ProactorEventLoop` pipe issues.
  - Monkeypatched `pytest-socket` to prevent internal asyncio pipes from triggering `SocketBlockedError`.
- **API Exception Standardization**: Standardized the instantiation of `ResponseErrorException` and `ResponseErrorLoginRequiredException` in tests to ensure they include required `code` and `message` arguments, matching the underlying library's signature.
- **Test Alignment**:
  - Re-aligned `test_get_data_partial_failure` to reflect that `device_information` is now a critical, mandatory field.
  - Updated `test_select.py` to verify human-readable labels (e.g., "Auto", "4G Only") instead of technical numeric codes.
  - Updated SMS Storage Full tests to use the corrected `monitoring_check_notifications` data source.

### Fixed

- **Pytest Configuration**: Removed the deprecated/invalid `allow_hosts` option from `pyproject.toml` to eliminate test suite warnings.

---

## [1.0.1-dev9] - 2026-05-02 - Entity Configuration: Long-Term Statistics State Classes and Network Mode Text

### Summary

Added state_class for total connection durations and mapped technical network mode PLMN codes to text.

### Added

- **Long-Term Statistics Support**: Added `state_class` to key sensors to enable Home Assistant long-term statistics.
  - `TOTAL_INCREASING`: Total Duration, Connection Duration, Uptime Duration.
  - `TOTAL`: Month Download (GB), Month Upload (GB).
- **Human-Readable Network Mode**:
  - Added a diagnostic sensor that maps technical PLMN/Network codes to readable text (e.g., "4G/3G Auto").
  - Refactored the "Preferred Network Mode" select entity to use these readable labels in the dropdown while maintaining technical code mapping for the API.

### Changed

- **Entity Naming Consolidation**:
  - Renamed **Total Connection Duration** -> **Total Duration**.
  - Renamed **Total Connection Uptime** -> **Total Uptime**.
  - Renamed **Current Connection Uptime** -> **Connection Uptime**.
  - Renamed **Current Connection Duration** -> **Connection Duration**.
- **5G Rank Refinement**: Reverted "5G Rank" to a raw numeric measurement (1-4) and moved it to the standard Sensor category (from Diagnostic) for better historical charting.
- **Entity Defaults**: Ensured all duration and uptime sensors are disabled by default to minimize UI clutter for new users.
- **Wi-Fi Guest Network**: Explicitly named and translated the Guest Wi-Fi switch (previously appeared as the device name).

### Fixed

- **SMS Storage Full Source**: Corrected the data source for the SMS Storage Full binary sensor to use `monitoring_check_notifications`, matching reference behavior and resolving the "Unknown" state.

---

## [1.0.1-dev8] - 2026-05-02 - Session Management: Seamless Mid-Fetch Retry and Entity Icons Update

### Summary

Added automatic reauthentication on mid-fetch session timeouts and refreshed icons across 35 entities.

### Added

- **Immediate Session Retry**: Implemented a seamless retry mechanism in the coordinator. If a session expires mid-fetch, the integration now immediately re-authenticates and retries the fetch within the same cycle, eliminating periodic "session timeout" warnings and data delays.

### Changed

- **Entity Metadata & Icons**:
  - Moved **Operator** entity to the **Diagnostic** category.
  - Set **Signal Bars** as a **Measurement** sensor for better historical tracking.
  - Corrected scaling for **Secondary Frequency** sensors (divided by 1000 to match primary MHz scaling).
  - Updated icons for over 35 entities, including new directional icons for 5G bandwidth and messaging icons for SMS Outboxes to ensure proper display in the HA UI.

### Fixed

- **Frequency Scaling**: Resolved issue where secondary LTE frequency sensors were reporting values 100x higher than valid MHz ranges.

---

## [1.0.1-dev7] - 2026-05-02 - Error Handling: Typed Session Exceptions and Critical Data Fast-Fail

### Summary

Implemented typed exception catching for session timeouts and added fast-fail validation on device info.

### Changed

- **Robust Session Recovery**: Refactored `api.py` to use typed exceptions from the `huawei-lte-api` library (`ResponseErrorLoginRequiredException`, `ResponseErrorException`), enabling more reliable detection of session timeouts.
- **Error Code Detection**: Implemented explicit monitoring for router error codes `100002` (Not logged in), `125002` (Session timeout), and `125003` (Token error) during data fetch cycles to trigger immediate reauthentication.

### Fixed

- **Silent Fetch Failures**: Resolved "Critical data missing from fetch" errors by implementing a "Fast-Fail" mechanism for the `device_information` endpoint. Transient API errors for critical data are now properly surfaced as warnings and abort the fetch safely, rather than being swallowed as debug noise.
- **Reliability Test Coverage**: Expanded the reliability test suite to verify the new typed exception handling and critical key failure paths.

---

## [1.0.1-dev6] - 2026-05-02 - Architecture: Shared Device Info Helper and Security Hardening

### Summary

Extracted shared build_device_info helper, sanitized SMS payloads from logs, and closed service unregistration leak.

### Added

- **send_sms Validation**: Implemented strict `voluptuous` schema validation for the `send_sms` service to ensure payloads are well-formed before API execution.

### Changed

- **Architectural Consolidation**: Extracted `device_info` generation into a shared `build_device_info` helper to enforce DRY principles across 7 platform files.
- **Signal Parsing Consolidation**: Removed redundant string parsing functions, making `helpers.py` the single source of truth for numeric sanitization (`parse_signal_value`) and network type mapping.
- **Auth Error Handling**: Switched from fragile string matching to catching specific library exceptions (`LoginErrorPasswordWrongException`, etc.) for robust auth failure detection.
- **Unit Standardization**: Replaced raw string units with Home Assistant constants (`UnitOfInformation.GIGABYTES`, `UnitOfFrequency.MEGAHERTZ`).

### Fixed

- **Critical Service Leak**: Fixed `send_sms` service not being unregistered during integration unload.
- **Configuration URL**: Resolved double-scheme (`http://http://`) bug in the Device Registry `configuration_url`.
- **Data Guard Propagation**: Fixed resilience logic improperly swallowing the `UpdateFailed` exception from the Critical Data Guard.
- **PII Leakage**: Redacted raw SMS contents and phone numbers from default logs.
- **False State Reporting**: Fixed `lte_ca` sensor reporting "disabled" instead of "Unavailable" when data was missing.
- **Client Tracking Logic**: Fixed `device_tracker` incorrectly assuming a missing `Active` field meant a client was connected.
- **Logout on Unload**: Integration now correctly calls `api.logout()` during shutdown to prevent holding zombie sessions on the router.

---

## [1.0.1-dev5] - 2026-05-02 - Test Suite: Reliability Test Suite and Diagnostic Traceback Validation

### Summary

Implemented reliability tests for mid-fetch recovery and critical key rejection.

### Added

- **Reliability Test Suite**: Implemented `tests/test_reliability_ext.py` to specifically target and verify the complex error handling and resilience logic.
  - Added tests for mid-fetch session expiration and automatic reauthentication.
  - Added tests for the **Critical Data Guard** to ensure partial responses are correctly rejected.
  - Verified `_LOGGER.exception()` tracebacks in critical failure paths.

### Changed

- **Codebase Maintenance**: Performed project-wide linting and formatting (Ruff, Prettier) to ensure 100% adherence to "PlayFaster" idiomatic standards.

---

## [1.0.1-dev4] - 2026-05-02 - Coordinator Architecture: Critical Data Guard and Traceback Logging

### Summary

Implemented coordinator critical data guard to prevent partial fetches from clearing sensor states.

### Added

- **Logging Strategy Refinement**: Implemented high-fidelity diagnostics across all platforms.
  - Switched to `_LOGGER.exception()` in all critical failure paths to provide full tracebacks in Home Assistant logs.
  - Downgraded "Session Expired" mid-fetch warnings to `DEBUG` level to reduce log noise during normal reauthentication cycles.
  - Verified strict credential sanitization in all debug log calls.

### Fixed

- **Partial Entity Failure**: Resolved issue where SMS, System, and Client entities would become 'Unknown' due to silent session timeouts mid-fetch.
  - Implemented mid-fetch error detection for session timeouts (125002/125003) in `api.py`.
  - Added a **Critical Data Guard** in the coordinator to reject fetches missing essential keys like `device_information`, preventing "partial success" objects from clearing sensors.
  - Integrated authentication failures into the 3-strike resilience logic to hold last known good data during transient session drops.

## [1.0.1-dev3] - 2026-05-02 - Entity Engine: Min/Max Guard Bands and SMS Parsing

### Summary

Implemented declarative min/max guard bands across 80 numeric sensors and added SMS event triggers.

### Added

- **Declarative Guard Bands**: Implemented comprehensive min/max limits for over 80 numeric sensors. Centralized validation in `native_value` to return `None` (Unavailable) for out-of-bounds data, protecting Home Assistant's long-term statistics.
- **Robust SMS Parsing**: Implemented a resilient parser in `helpers.py` that handles varied router responses (single dictionary vs. multi-message list) and metadata offsets.
- **SMS Event Firing**: Added `huawei_router_5g_sms_received` firing in the coordinator when new messages are detected at the top of the inbox.
- **send_sms Service**: Implemented the `send_sms` service with support for multiple recipients and message content.
- **Numeric Sanitization**: Added `_safe_float` and `_safe_int` helpers to strip technical suffixes ('dBm', 'MHz', 'mbps') from API strings before conversion.

### Changed

- **Sub-device Reorganization**: Finalized grouping into 5 logical sub-devices: **System, Signal, Data, SMS, and Clients**.
- **Data Categories**: Relocated rapidly changing signal metrics (RSRP, RSRQ, SINR, RSSI) from the 'Diagnostic' to the 'Sensor' category.
- **Unit Normalization**: Ensured all data volume sensors use `UnitOfInformation.BYTES` and signal metrics use `dBm`/`dB`.

### Fixed

- **SMS Null Handling**: Fixed `AttributeError` for the `last_sms` sensor by adding coordinator data null checks.
- **Registry Stability**: Normalized all MAC identifiers to a consistent lowercase, colon-less format for stable `unique_id` generation.
- **Linting & Formatting**: Resolved all Ruff violations and formatted codebase with Prettier.

---

## [1.0.1-dev2] - 2026-05-02 - Multi-Platform Engine: Eighty Sensor Descriptions and Six Platforms

### Summary

Implemented declarative entity engine spanning 80 sensors across binary sensor, button, number, select, switch, and device tracker platforms.

### Added

- **Entity Engine Implementation**: Defined over 80 sensors using the declarative `HuaweiSensorEntityDescription` pattern.
- **Multi-Platform Support**:
  - **Binary Sensor**: Connectivity, WiFi status, and SMS storage full flags.
  - **Button**: Reboot and Clear Traffic Statistics actions.
  - **Number**: Persistent UI slider for Polling Interval (30s - 3600s) with debounced application.
  - **Select**: Network Mode selection (Auto, 4G Only, 5G Only, etc.).
  - **Switch**: Pause Polling, Mobile Data toggle, and Guest WiFi control.
  - **Device Tracker**: Dynamic discovery and tracking of LAN/WLAN clients.
- **Sub-Device Chaining**: Implemented `via_device` linking to ensure all sub-devices (Signal, Data, etc.) correctly parent to the System root device.

### Changed

- **Duration Sensors**: Implemented dual sensors for durations (raw seconds as DURATION and calculated TIMESTAMP) for Uptime and Connection Time.

---

## [1.0.1-dev1] - 2026-05-02 - Core Architecture: DataUpdateCoordinator, API Wrapper, and Non-Blocking Startup

### Summary

Created async DataUpdateCoordinator with 3-strike failure resistance, async API wrapper, and non-blocking setup.

### Added

- **Core Architecture**: Implemented `HuaweiRouter5GDataUpdateCoordinator` with "3-strike" failure counter to mask transient network glitches.
- **API Integration**: Created `HuaweiRouterAPI` async wrapper for the `huawei-lte-api` library.
- **Flat Identity Pattern**: Implemented hardware metadata persistence (Model, MAC, Version) in `ConfigEntry.data` during initial setup.
- **Non-Blocking Startup**: Migrated initialization logic to `entry.async_create_background_task` for 0ms impact on Home Assistant boot time.
- **Config Flow**: Developed a robust config flow with credential validation and model discovery.

---

## [1.0.0] - 2026-05-02 - Release: Initial Baseline Project Structure

### Summary

Initial project release establishing baseline repository structure adhering to PlayFaster architectural standards.

### Added

- **Baseline Project Structure**: Baseline project structure following "PlayFaster" v1.2 architectural standards.

---

### Format

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Entry structure — headers, titles, category headings and the split between this file and its counterpart — follows `.shared/dev_std/changelog_format.md`.

---

## Document Audit Status

- **Headers Checked**: `1.2.4-dev0` down to `1.0.0` (187 entries verified per CF-101) · 2026-10-09
- **Bullets Checked**: `1.2.4-dev0` down to `1.0.0` (187 entries verified per CF-102) · 2026-10-09
- **Specification**: Follows `changelog_format.md` (maintainer engineering voice; zero data loss)

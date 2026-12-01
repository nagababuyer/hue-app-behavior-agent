# ARCHITECTURE.md — Behavior-Aware Product Insights Agent

## 1. Executive Summary & Architectural Vision
The **Behavior-Aware Product Insights Agent** bridges the gap between product analytics (**Amplitude**) and application implementation (**App Repository**). Instead of forcing analysts and engineers to manually triangulate funnel drop-offs against recent pull requests or hidden feature flags, this agent correlates behavioral anomalies directly with code paths, screen flows, and release timelines—producing evidence-backed product hypotheses and instrumentation audits.

> **Prerequisite Dependency:** This architecture assumes **Stage 1** (Unified Data Layer / governed KPI & event taxonomy) and **Stage 2** (Tool-Enabled Analytics Agent) are operational.

---

## 2. System Context & High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        USER / PRODUCT TEAM INTERFACE                    │
│              (Slack Bot / Internal Web UI / Scheduled Digest)           │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                       AGENT ORCHESTRATOR (Control Plane)                │
│  ┌───────────────────┐  ┌───────────────────┐  ┌─────────────────────┐  │
│  │ Query Planner &   │  │ Hypothesis &      │  │ Guardrails &        │  │
│  │ Task Decomposer   │  │ Synthesis Engine  │  │ PII/Policy Filter   │  │
│  └─────────┬─────────┘  └─────────▲─────────┘  └──────────┬──────────┘  │
└────────────┼──────────────────────┼───────────────────────┼─────────────┘
             │                      │                       │
     ┌───────┴───────┐      ┌───────┴───────┐       ┌───────┴───────┐
     ▼               ▼      │               │       ▼               ▼
┌──────────┐   ┌────────────┴───┐     ┌─────┴──────────┐   ┌──────────────┐
│AMPLITUDE │   │ CODE & RELEASE │     │  KNOWLEDGE &   │   │ OBSERVABILITY│
│MCP / API │   │   INDEXER      │     │ TAXONOMY STORE │   │  & AUDIT LOG │
└────┬─────┘   └───────┬────────┘     └───────┬────────┘   └──────────────┘
     │                 │                      │
     ▼                 ▼                      ▼
┌──────────┐   ┌────────────────┐     ┌────────────────┐
│Amplitude │   │  App Git Repo  │     │   Canonical    │
│Data/Chart│   │ (Read-Only) +  │     │ Event Taxonomy │
│   APIs   │   │  CI/CD Releases│     │ (Stage 1 Data) │
└──────────┘   └────────────────┘     └────────────────┘
```

---

## 3. Core Components

### 3.1. Code & Release Intelligence Pipeline (Offline / Event-Driven)
Because raw repositories are too large and noisy to query naively at runtime, a background ingestion pipeline parses the codebase on every merge to `main` and builds a structured **App Behavior Graph**:
* **AST & Static Analytics Extractor:** Uses Tree-sitter / AST parsers to locate analytics SDK calls (e.g., `amplitude.track(...)`, `logEvent(...)`), extracting exact event names, property schemas, file paths, and line numbers.
* **Screen & Navigation Mapper:** Parses router configurations (e.g., React Navigation, Next.js App Router, SwiftUI/Android Navigation graphs) to map user journeys and screen-to-screen transitions.
* **Feature Flag & Experiment Scanner:** Identifies feature flag evaluations (e.g., LaunchDarkly, Statsig, custom remote config) guarding specific UI components or checkout logic.
* **Release & Diff Indexer:** Maps git commits, PR descriptions, and deployment timestamps to affected screens and events so behavioral shifts can be aligned against release windows.

### 3.2. Behavioral Analytics Connector (Amplitude Tooling)
Wraps Amplitude's REST APIs (Dashboard, Chart, Funnel, Segmentation, and Taxonomy APIs) into deterministic, read-only agent tools:
* `get_funnel_conversion(funnel_id, date_range, group_by)`: Retrieves step-by-step drop-offs and segment breakdowns (OS, app version, country, experiment variant).
* `detect_metric_anomalies(metric_id, lookback_days)`: Identifies statistically significant spikes or drops in event volume or conversion rates.
* `get_user_paths(start_event, end_event, cohort)`: Surfaces common navigation loops, rage-clicks, or unexpected exit events.
* **Privacy Enforcement:** Queries aggregate endpoints only. User-level lookup endpoints (`/useractivity`, `/usersearch`) are strictly disabled at the API token and proxy layer.

### 3.3. Canonical Taxonomy & Semantic Join Layer
Solves the **Event-to-Code Traceability** problem:
* Maintains a living mapping table linking **Canonical KPIs (Stage 1)** <-> **Amplitude Event Names** <-> **Codebase Symbol/File Locations**.
* Flags **Orphan Events** (fired in code, absent from canonical taxonomy) and **Dead Events** (defined in taxonomy/Amplitude, unreachable or removed in current `main` branch).

### 3.4. Agent Orchestrator & Reasoning Loop
Follows a structured **Observe -> Hypothesize -> Verify -> Recommend** workflow:
1. **Behavioral Triage:** Queries Amplitude to isolate *where* and *when* a drop-off or anomaly occurred (e.g., *"Checkout completion dropped 14% on iOS v4.12 starting Oct 14"*).
2. **Temporal & Structural Lookup:** Queries the Code & Release Index for commits, PRs, or feature flag rollouts affecting the checkout flow around Oct 14 or bundled in `v4.12`.
3. **Code Path Inspection:** Reads the specific diff or component logic (e.g., new validation regex added to the postal code field in `AddressForm.tsx`).
4. **Correlation vs. Causation Guardrail:** Formats all findings explicitly as **testable hypotheses** with confidence scores and supporting evidence—never stating unverified causality as absolute fact.

---

## 4. End-to-End Execution Flow (Example: Checkout Drop-off)

```
User/Trigger: "Why did checkout conversion drop by 12% over the last 7 days?"
  │
  ├─► [1. Amplitude Tool] Fetch funnel breakdown by App Version, OS, and Flag Variant.
  │     └─ Finding: Drop isolated to App v3.8.0 (released Tuesday); step `Payment_Submitted` fell 18%.
  │
  ├─► [2. Taxonomy Store] Resolve `Payment_Submitted` & preceding step `Address_Confirmed`.
  │     └─ Mapping: `src/features/checkout/screens/PaymentScreen.tsx` & `AddressForm.tsx`.
  │
  ├─► [3. Code & Release Index] Query git history & PRs touching `src/features/checkout/` in v3.8.0.
  │     └─ Finding: PR #1402 ("Enforce strict ZIP+4 validation") merged prior to v3.8.0 cut.
  │     └─ Gap Detected: Validation error state triggers a UI toast, but fires NO error event to Amplitude.
  │
  └─► [4. Output Synthesis] Return structured report:
        • Hypothesis (High Confidence): Strict ZIP validation in PR #1402 blocks valid users silently.
        • Evidence: 18% drop starts strictly on v3.8.0; zero drop on v3.7.x.
        • Instrumentation Gap: Missing `Checkout_Validation_Failed` event in `AddressForm.tsx:L112`.
        • Recommended Next Steps: A/B test relaxed validation; add error tracking event.
```

---

## 5. Output Schema Specification
Every agent investigation outputs a standardized JSON/Markdown artifact ready for Jira/Linear or experiment backlogs:

```json
{
  "insight_id": "INS-2026-042",
  "priority": "P1",
  "summary": "Checkout drop-off on iOS v3.8.0 correlates with strict postal code validation in PR #1402",
  "behavioral_evidence": {
    "metric": "Checkout Funnel (Address -> Payment)",
    "delta": "-18.2%",
    "affected_segment": "app_version == 3.8.0",
    "amplitude_chart_url": "https://app.amplitude.com/..."
  },
  "code_evidence": {
    "repository": "org/consumer-app",
    "files": ["src/features/checkout/AddressForm.tsx"],
    "related_prs": ["#1402"],
    "feature_flags": ["ff_new_address_validator"]
  },
  "hypothesis": "If we allow standard 5-digit postal codes without requiring ZIP+4 formatting, checkout completion will recover by ~15%.",
  "tracking_gaps": [
    {
      "type": "MISSING_ERROR_EVENT",
      "location": "src/features/checkout/AddressForm.tsx:112",
      "recommendation": "Instrument `checkout_validation_error` with `field_name` property."
    }
  ]
}
```

---

## 6. Cross-Cutting Concerns & Mitigations

| Area | Architectural Control |
| :--- | :--- |
| **Security** | • GitHub/GitLab App token scoped strictly to `contents:read` and `pull_requests:read` on approved app repos.<br>• Sensitive paths (e.g., `/auth`, `/crypto`, `.env*`, payment secret handlers) excluded via `.agentignore` during indexing.<br>• All API keys stored in Secrets Manager with short-lived IAM roles. |
| **Privacy** | • Zero access to raw Amplitude event streams containing device IDs, emails, or IP addresses.<br>• Agent restricted exclusively to aggregated cohort/funnel endpoints.<br>• Regex/NER scrubber strips accidental PII from commit messages or code comments before LLM context injection. |
| **Governance** | • Single source of truth for KPI definitions pulled from Stage 1 Semantic Layer.<br>• Agent cannot open PRs, merge code, or toggle production feature flags (strictly advisory). |
| **Observability** | • OpenTelemetry traces log every tool invocation, Amplitude query payload, file read, and token usage.<br>• Immutable audit trail records *who* asked *what* and *which* repository files were accessed.<br>• Weekly automated sync verifies index freshness against `HEAD`. |
| **Quality** | • **Golden Benchmark Suite:** 25 historical incidents (known bugs, flag rollouts, tracking regressions) replayed on every prompt/model update.<br>• **Citation Verification:** Automated post-processor verifies that every cited file path, line number, and PR exists in the repository before displaying to the user. |

---

## 7. Key Risks & Mitigations

1. **Dynamic / Obfuscated Event Names:**
   * *Risk:* Events constructed dynamically (e.g., ``track(`${screenName}_clicked`)``) evade simple string search.
   * *Mitigation:* AST analyzer resolves local constants and enum mappings; unresolvable dynamic wrappers are flagged in the Taxonomy Store for manual review.
2. **Spurious Correlation:**
   * *Risk:* Coincidental timing between a release and an external event (e.g., marketing campaign or holiday traffic).
   * *Mitigation:* Agent is prompted and structurally constrained to check segment isolation (e.g., comparing upgraded vs. non-upgraded app versions in the same time window) and frame outputs strictly as falsifiable hypotheses.
3. **Repository Context Bloat:**
   * *Risk:* Monorepos exceed LLM context windows and degrade reasoning accuracy.
   * *Mitigation:* Two-stage retrieval—first query the lightweight **App Behavior Graph** (metadata + AST index), then load only the specific diffs/functions (<500 lines) relevant to the affected funnel steps.

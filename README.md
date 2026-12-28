# Genaibank Agentic SDLC Pipeline

> **Version 2.5.0** · React Native Digital Banking · GitHub Copilot Agent Mode

This folder contains the entire agentic CI/CD brain of the Genaibank mobile app. It powers a **28-agent, 10-gate automated SDLC pipeline** that takes a plain-text feature description all the way through requirements, planning, implementation, review, testing, audits, and release — with zero manual handoffs.

---

## Folder Structure

```
.github/
├── README.md                       ← You are here
├── copilot-instructions.md         ← Master rules loaded by every agent
├── pipeline-config.yaml            ← Gate definitions, model assignments, budgets
├── agents/                         ← 36 agent definition files (.agent.md)
├── instructions/                   ← 17 instruction files (.instructions.md)
└── enforcement/                    ← TypeScript enforcers, schemas, templates, scripts
    ├── *.enforcer.ts               ← Gate-specific validation logic
    ├── types.ts / index.ts         ← Shared types
    ├── constants/                  ← Shared rule constants
    ├── patterns/                   ← Canonical ✅/❌ code examples per gate
    ├── schemas/                    ← JSON schemas for pipeline artifacts
    ├── scripts/                    ← Shell scripts invoked by agents
    └── templates/                  ← Markdown/PlantUML templates for gate outputs
```

---

## Quick Start

```bash
# Full pipeline run (feature, bugfix, refactor)
@sdlc-pipeline-orchestrator BANK-123: <feature description>

# Validation only (health check on existing code)
@sdlc-pipeline-orchestrator validate

# Resume from last checkpoint
@sdlc-pipeline-orchestrator resume

# Standalone agents (without full pipeline)
@sdlc-g2-rn-developer <task>
@sdlc-g2.5-security-specialist
@RN Code Reviewer <files>
```

---

## Pipeline Flow Diagram

```mermaid
flowchart TD
    User(["👤 Developer\nFeature Request"])
    Orch["🎯 Pipeline Orchestrator\nsdlc-pipeline-orchestrator"]

    subgraph G0["Gate 0 · Entry"]
        G0A["📋 Requirements Analyst\nsdlc-g0-requirements-analyst\nAcceptance criteria, problem-spec.md"]
        G0B["🏗️ Arch Drift Detector\nsdlc-g0.7-arch-drift\n(conditional: >1 module changed)"]
    end

    subgraph G1["Gate 1 · Planning"]
        G1A["🗺️ Change Area Mapper\nsdlc-g1-change-area-mapper\nMap files → modules"]
        G1B["📐 Feature Planner\nsdlc-g1-feature-planner\nUser stories + dev plan"]
        G1C["📊 Diagram Generator\nsdlc-g1.5-diagram-generator\nPlantUML diagrams (optional)"]
    end

    subgraph G2["Gate 2 · Implementation & Quality"]
        G2A["⚙️ RN Developer\nsdlc-g2-rn-developer\nProduction-ready code"]
        G2B["🔍 Lint\nsdlc-g2.1-lint\nESLint"]
        G2C["✅ TypeCheck\nsdlc-g2.2-typecheck\nTypeScript compiler"]
        G2D["📏 Framework Rules\nsdlc-g2.3-framework-rules\nConventions check"]
        G2E["🔄 Circular Deps\nsdlc-g2.4-circular-deps\nDependency graph"]
        G2F["🔐 Security\nsdlc-g2.5-security-specialist\nOWASP audit"]
        G2G["🚧 Import Boundary\nsdlc-g2.6-import-boundary\nModule isolation"]
        G2H["📡 API Contract\nsdlc-g2.7-api-contract\nTyped service contracts"]
        G2I["📊 Observability\nsdlc-g2.8-observability\nAnalytics events + PII"]
        G2J["🔧 Auto-Fixer\nsdlc-g2.75-fixer\n(on gate failure, max 3 iters)"]
    end

    subgraph G3["Gate 3 · Review"]
        G3A["👁️ Senior Reviewer\nsdlc-g3-senior-reviewer\nArchitecture + code quality"]
    end

    subgraph G4["Gate 4 · Testing"]
        G4A["📋 Test Planner\nsdlc-g4-test-planner\nTest strategy"]
        G4B["🧪 Unit Test Dev\nsdlc-g4-unit-test-developer\nHooks, sagas, slices"]
        G4C["🔗 Integration Test Dev\nsdlc-g4-integration-test-developer\nComponent + hook wired"]
        G4D["🎭 E2E Test Dev\nsdlc-g4-e2e-test-developer\nDetox full flows"]
        G4E["▶️ Test Executor\nsdlc-g4-test-executor\nJest + coverage"]
        G4F["🔧 Test Fixer\nsdlc-g4-test-fixer\n(interactive, on failure)"]
        G4G["📜 Contract Test\nsdlc-g4.5-contract-test\nService typed contracts"]
    end

    subgraph G5_8["Gates 5–8 · Audits & Completion"]
        G5["⚡ Performance Auditor\nsdlc-g5-performance-auditor\nBundle, TTI, memory"]
        G6["♿ Accessibility Auditor\nsdlc-g6-accessibility-auditor\nVoiceOver, testID, WCAG"]
        G7["🛡️ Dependency Auditor\nsdlc-g7-dependency-auditor\nnpm audit (Critical/High block)"]
        G8A["📈 Dashboard Generator\nsdlc-g8-dashboard-generator\nFinal pipeline report"]
        G8B["🧠 Meta-Learner\nsdlc-g8-meta-learner\nUpdate .github/ from learnings"]
    end

    G9["🚀 Release Readiness\nsdlc-g9-release-readiness\n(conditional: release_type set)"]

    User --> Orch
    Orch --> G0A
    G0A --> G0B
    G0B --> G1A
    G1A --> G1B
    G1B --> G1C
    G1C --> G2A
    G2A --> G2B
    G2A --> G2C
    G2A --> G2D
    G2A --> G2E
    G2A --> G2F
    G2A --> G2G
    G2A --> G2H
    G2A --> G2I
    G2F -.->|"fails"| G2J
    G2D -.->|"fails"| G2J
    G2B --> G3A
    G2C --> G3A
    G2D --> G3A
    G2E --> G3A
    G2F --> G3A
    G2G --> G3A
    G2H --> G3A
    G2I --> G3A
    G3A --> G4A
    G4A --> G4B
    G4A --> G4C
    G4A --> G4D
    G4B --> G4E
    G4C --> G4E
    G4D --> G4E
    G4E -.->|"fails"| G4F
    G4E --> G4G
    G4G --> G5
    G5 --> G6
    G6 --> G7
    G7 --> G8A
    G7 --> G8B
    G8A --> G9
    G8B --> G9

    style User fill:#4A90D9,color:#fff
    style Orch fill:#7B68EE,color:#fff
    style G0 fill:#FFF3CD
    style G1 fill:#D4EDDA
    style G2 fill:#CCE5FF
    style G3 fill:#F8D7DA
    style G4 fill:#D1ECF1
    style G5_8 fill:#E2E3E5
    style G9 fill:#FFC107,color:#000
```

---

## Agent Catalogue

### Core Orchestration

| Agent | Gate | Model | Blocking | Description |
|-------|------|-------|----------|-------------|
| [`sdlc-pipeline-orchestrator`](agents/sdlc-pipeline-orchestrator.agent.md) | Entry Point | Claude Sonnet 4.6 | — | Main coordinator. Single entry point for full pipeline, validate-only, and checkpoint resume. Manages state in `/memories/session/pipeline-state.json`. |
| [`change-detector`](agents/change-detector.agent.md) | Pre-flight | Claude Haiku 4.5 | No | Detects git changes, categorizes by priority, writes `change-manifest.json`. Returns a `detection_id` to the orchestrator. |
| [`metrics-tracker`](agents/metrics-tracker.agent.md) | Cross-cutting | — | No | Tracks token usage, performance timing, and cost estimates across the entire pipeline run. |

---

### Gate 0 — Entry & Requirements

| Agent | Model | Blocking | Description |
|-------|-------|----------|-------------|
| [`sdlc-g0-requirements-analyst`](agents/sdlc-g0-requirements-analyst.agent.md) | Claude Sonnet 4.6 | ✅ Yes | Validates the feature description, generates acceptance criteria with REQ-XXX IDs, confirms prerequisites (clean git, `.env.example`), and produces `problem-spec.md`. Checks for design artifact presence and blocks G0.5 if a UI task has no Figma/screenshot. |
| [`sdlc-g0.7-arch-drift`](agents/sdlc-g0.7-arch-drift.agent.md) | Claude Sonnet 4.6 | ✅ Yes | **Conditional** (>1 module changed). Validates cross-module interactions against the approved dependency graph and G1.5 sequence diagrams. Blocks on new circular dependencies or illegal imports. |

---

### Gate 1 — Planning

| Agent | Model | Blocking | Description |
|-------|-------|----------|-------------|
| [`sdlc-g1-change-area-mapper`](agents/sdlc-g1-change-area-mapper.agent.md) | Claude Sonnet 4.6 | No | Maps changed files to their owning feature module and layer. Identifies cross-module impact and corresponding test files. |
| [`sdlc-g1-feature-planner`](agents/sdlc-g1-feature-planner.agent.md) | Claude Sonnet 4.6 | ✅ Yes | Decomposes `problem-spec.md` into dependency-ordered user stories (data → async → UI → navigation → tests). Presents the plan for user approval before implementation begins. |
| [`sdlc-g1.5-diagram-generator`](agents/sdlc-g1.5-diagram-generator.agent.md) | Claude Sonnet 4.6 | No | Generates PlantUML module relationship, sequence, and Redux data-flow diagrams. Non-blocking — informational only. |

---

### Gate 2 — Implementation

| Agent | Model | Blocking | Description |
|-------|-------|----------|-------------|
| [`sdlc-g2-rn-developer`](agents/sdlc-g2-rn-developer.agent.md) | Claude Sonnet 4.6 | ✅ Yes | Generates production-ready React Native code following all Genaibank standards: module boundaries, mandatory API call chain (`hook → saga → service → ApiService`), component folder structure, Redux patterns, TypeScript strict mode. Also works standalone. |
| [`sdlc-g2.1-lint`](agents/sdlc-g2.1-lint.agent.md) | GPT-5 mini | ✅ Yes | Runs ESLint on all changed files. Categorizes violations by severity (error/warning). Attempts auto-fix for fixable issues. |
| [`sdlc-g2.2-typecheck`](agents/sdlc-g2.2-typecheck.agent.md) | GPT-5 mini | ✅ Yes | Runs TypeScript compiler check. Verifies `tsconfig.json` does not exclude test files (false-positive prevention). |
| [`sdlc-g2.3-framework-rules`](agents/sdlc-g2.3-framework-rules.agent.md) | Gemini 3 Flash | ✅ Yes | Validates all conventions in `copilot-instructions.md`: component syntax, folder structure, import aliases, state management patterns, API call chain completeness. |
| [`sdlc-g2.4-circular-deps`](agents/sdlc-g2.4-circular-deps.agent.md) | GPT-5 mini | ✅ Yes | Runs `madge` to detect circular import chains. Reports cycles with full file paths. |
| [`sdlc-g2.5-security-specialist`](agents/sdlc-g2.5-security-specialist.agent.md) | Claude Sonnet 4.6 | ✅ Yes (Critical/High) | OWASP audit: hardcoded secrets, insecure storage (AsyncStorage/MMKV for tokens), unvalidated input, `Math.random()` in security paths, MPIN passed via navigation params. Blocks on Critical/High findings. |
| [`sdlc-g2.6-import-boundary`](agents/sdlc-g2.6-import-boundary.agent.md) | Claude Sonnet 4.6 | ✅ Yes | Validates the module dependency graph. Detects cross-module deep imports and lateral dependencies between feature modules. |
| [`sdlc-g2.7-api-contract`](agents/sdlc-g2.7-api-contract.agent.md) | GPT-5 mini | ✅ Yes | Validates every service function has typed `Request`/`Response` interfaces. Blocks on `any` in the service layer. |
| [`sdlc-g2.8-observability`](agents/sdlc-g2.8-observability.agent.md) | Gemini 3 Flash | No | Checks that new screens fire `screen_view` analytics events and key user actions fire named analytics events. Flags PII in event properties. |
| [`sdlc-g2.75-fixer`](agents/sdlc-g2.75-fixer.agent.md) | Claude Sonnet 4.6 | — | **Auto-fixer** invoked when G2.3 or G2.5 fails. Applies targeted fixes (import paths, missing testIDs, inline colors, isLoading pattern). Max 3 iterations per gate. |

---

### Gate 3 — Review

| Agent | Model | Blocking | Description |
|-------|-------|----------|-------------|
| [`sdlc-g3-senior-reviewer`](agents/sdlc-g3-senior-reviewer.agent.md) | Claude Sonnet 4.6 | ✅ Yes (🔴 findings) | Single-pass combined architecture + code quality review. Covers module boundary integrity, state architecture, async flow, component design, atomic design enforcement, and React anti-patterns. Reports with 🔴/🟡/ℹ️ severity prefix. |
| [`rn-code-reviewer`](agents/rn-code-reviewer.agent.md) | Claude Sonnet 4.6 | No | Read-only standalone reviewer. Checks module boundaries, component standards, atomic design compliance, API chain completeness. Never edits files. |

---

### Gate 4 — Testing

| Agent | Model | Blocking | Description |
|-------|-------|----------|-------------|
| [`sdlc-g4-test-planner`](agents/sdlc-g4-test-planner.agent.md) | Claude Sonnet 4.6 | ✅ Yes | Maps every REQ-ID to specific unit/integration/E2E test cases before any test code is written. Sets coverage targets (≥80%) per file. |
| [`sdlc-g4-unit-test-developer`](agents/sdlc-g4-unit-test-developer.agent.md) | Claude Sonnet 4.6 | ✅ Yes | Writes unit tests for hooks, sagas, slice reducers, selectors, and service functions. Uses `renderHook`, `runSaga`, typed mocks. |
| [`sdlc-g4-integration-test-developer`](agents/sdlc-g4-integration-test-developer.agent.md) | Claude Sonnet 4.6 | ✅ Yes | Writes integration tests for components wired with their hooks and a mocked Redux store. |
| [`sdlc-g4-e2e-test-developer`](agents/sdlc-g4-e2e-test-developer.agent.md) | Claude Sonnet 4.6 | No | Writes Detox E2E tests for complete user journeys — happy path, error path, navigation flow. |
| [`sdlc-g4-test-executor`](agents/sdlc-g4-test-executor.agent.md) | Claude Haiku 4.5 | ✅ Yes | Runs Jest, parses coverage reports, validates ≥80% thresholds. Triggers interactive auto-fix if failures detected. |
| [`sdlc-g4-test-fixer`](agents/sdlc-g4-test-fixer.agent.md) | Claude Sonnet 4.6 | — | Fixes Jest config, mock providers, async/timer isolation, and coverage gaps. Invoked interactively when G4 fails. |
| [`sdlc-g4.5-contract-test`](agents/sdlc-g4.5-contract-test.agent.md) | GPT-5 mini | ✅ Yes | Validates every touched service function has a typed contract test with success + failure + edge case coverage. |

---

### Gates 5–7 — Audits

| Agent | Model | Blocking | Description |
|-------|-------|----------|-------------|
| [`sdlc-g5-performance-auditor`](agents/sdlc-g5-performance-auditor.agent.md) | Gemini 3 Flash | No (advisory) | Measures bundle delta (warn >50 KB, block >100 KB), startup time (≤2s cold start, ≤1.5s TTI), skeleton loading presence, FlatList usage, and memory leak patterns. |
| [`sdlc-g6-accessibility-auditor`](agents/sdlc-g6-accessibility-auditor.agent.md) | Gemini 3 Flash | No (advisory) | Audits `testID`, `accessibilityLabel`, `accessibilityHint`, Dynamic Type support, touch target size (44×44 pt), WCAG 2.1 AA colour contrast, and keyboard nav on Android. |
| [`sdlc-g7-dependency-auditor`](agents/sdlc-g7-dependency-auditor.agent.md) | GPT-5 mini | ✅ Yes (Critical/High) | Runs `npm audit --production`. Blocks on Critical/High vulnerabilities in production deps. Warns on Medium/Low. |

---

### Gate 8 — Completion & Learning

| Agent | Model | Blocking | Description |
|-------|-------|----------|-------------|
| [`sdlc-g8-dashboard-generator`](agents/sdlc-g8-dashboard-generator.agent.md) | Claude Haiku 4.5 | No | Aggregates all gate reports, metrics, and findings into a single `pipeline-dashboard.md`. All metrics sourced strictly from file artifacts — no hallucinated values. |
| [`sdlc-g8-meta-learner`](agents/sdlc-g8-meta-learner.agent.md) | Claude Sonnet 4.6 | No | Analyses the completed run for recurring patterns and process inefficiencies. Directly updates `.github/` files and `/memories/repo/` so future runs benefit immediately. |

---

### Gate 9 — Release Readiness (Conditional)

| Agent | Model | Blocking | Description |
|-------|-------|----------|-------------|
| [`sdlc-g9-release-readiness`](agents/sdlc-g9-release-readiness.agent.md) | Claude Haiku 4.5 | ✅ Yes | **Conditional** (`release_type` set). Validates version consistency across `package.json`, `Info.plist`, `build.gradle`, CHANGELOG entry, no debug statements, `.env.example` in sync, no TODO/FIXME in changed files. |

---

### Utility Agents

| Agent | Model | Description |
|-------|-------|-------------|
| [`hooks-lint-agent`](agents/hooks-lint-agent.agent.md) | Claude Sonnet 4.6 | Validates React hooks correctness — exhaustive-deps, stale closures, forbidden patterns, and semantic loading-state logic. |
| [`sdlc-g2.4-circular-deps`](agents/sdlc-g2.4-circular-deps.agent.md) | GPT-5 mini | Standalone circular dependency detection using madge. |
| [`rn-microfrontend-standards`](agents/rn-microfrontend-standards.agent.md) | — | Legacy agent — superseded by `sdlc-g2-rn-developer`. |

---

## Gate Summary

| Gate ID | Name | Agents | Blocking | Conditional |
|---------|------|--------|----------|-------------|
| SDLC_G0_ENTRY | Requirements | g0-requirements-analyst | ✅ | No |
| SDLC_G0.7_ARCH_DRIFT | Arch Drift | g0.7-arch-drift | ✅ | >1 module changed |
| SDLC_G1_PLAN | Planning | g1-change-area-mapper, g1-feature-planner, g1.5-diagram-generator | ✅ | No |
| SDLC_G2_IMPLEMENTATION | Implementation | g2-rn-developer | ✅ | No |
| SDLC_G2_QUALITY | Quality Gates | g2.1–g2.8 (parallel) + g2.75-fixer | ✅ | No |
| SDLC_G3_REVIEW | Code Review | g3-senior-reviewer | ✅ (🔴 only) | No |
| SDLC_G4_TESTING | Testing | g4-test-planner, g4-unit/integration/e2e-test-developer, g4-test-executor, g4-test-fixer, g4.5-contract-test | ✅ | No |
| SDLC_G5_PERFORMANCE | Performance | g5-performance-auditor | No | No |
| SDLC_G6_ACCESSIBILITY | Accessibility | g6-accessibility-auditor | No | No |
| SDLC_G7_DEPENDENCIES | Dependencies | g7-dependency-auditor | ✅ (Critical/High) | No |
| SDLC_G8_COMPLETION | Completion | g8-dashboard-generator, g8-meta-learner | No | No |
| SDLC_G9_RELEASE | Release | g9-release-readiness | ✅ | `release_type` set |

---

## Instruction Files

Instruction files are loaded contextually based on the file paths being worked on (via `applyTo` patterns).

| File | Scope | Key Rules |
|------|-------|-----------|
| [`copilot-instructions.md`](copilot-instructions.md) | All files | Master rules — loaded by every agent |
| [`project-architecture.instructions.md`](instructions/project-architecture.instructions.md) | `src/**/*` | Module dependency graph, barrel imports, `genaibank/*` aliases |
| [`component-standards-base.instructions.md`](instructions/component-standards-base.instructions.md) | `src/**/components/**` | `React.FC<Props>` syntax, folder structure, logic in hooks |
| [`component-standards.instructions.md`](instructions/component-standards.instructions.md) | `src/**` | Extended component rules |
| [`component-refactoring.instructions.md`](instructions/component-refactoring.instructions.md) | `src/*/components/**` | Hook extraction, formatting utilities, style cleanup |
| [`state-and-api.instructions.md`](instructions/state-and-api.instructions.md) | `src/**/store\|sagas\|slices\|selectors\|services/**` | Mandatory API call chain, Redux patterns, saga rules |
| [`redux-standards.instructions.md`](instructions/redux-standards.instructions.md) | `src/store/**` | Slice structure, action naming, middleware setup |
| [`api-design.instructions.md`](instructions/api-design.instructions.md) | `src/**/services/**` | Typed request/response interfaces, generic ApiService calls |
| [`typescript-coding.instructions.md`](instructions/typescript-coding.instructions.md) | `src/**/*.{ts,tsx}` | No `any`, naming conventions, max 300 lines/file |
| [`ui-and-testing.instructions.md`](instructions/ui-and-testing.instructions.md) | `src/**/*.{tsx,test.*}` | Design tokens, `testID`, FlatList, ≥80% coverage |
| [`analytics.instructions.md`](instructions/analytics.instructions.md) | `src/**/*.{ts,tsx}` | Screen view events, action events, no PII |
| [`banking-standards.instructions.md`](instructions/banking-standards.instructions.md) | `src/**` | Banking domain-specific rules |
| [`native-integration.instructions.md`](instructions/native-integration.instructions.md) | `ios/**`, `android/**` | Native module patterns, bridge safety |
| [`security-and-review.instructions.md`](instructions/security-and-review.instructions.md) | `**/*` | OWASP essentials, `crypto.getRandomValues()`, no MPIN in nav params |
| [`sensitive-files.instructions.md`](instructions/sensitive-files.instructions.md) | `**/*` | Never read/write `.env` contents |
| [`release-management.instructions.md`](instructions/release-management.instructions.md) | `package.json`, `Info.plist`, `build.gradle`, `CHANGELOG.md` | Version consistency, CHANGELOG hygiene |
| [`pipeline-reference.instructions.md`](instructions/pipeline-reference.instructions.md) | `.github/agents/**` | Agent registry, gate sequence, model tiers |
| [`interactive-test-fixing.instructions.md`](instructions/interactive-test-fixing.instructions.md) | `.github/agents/sdlc-pipeline-orchestrator.agent.md` | Interactive test fix workflow |

---

## Enforcement Folder

The `enforcement/` folder contains TypeScript modules invoked by agents at runtime.

```
enforcement/
├── index.ts                        # Barrel — exports all enforcers
├── types.ts                        # GateResult, Finding, Severity types
├── pipeline-orchestrator.enforcer.ts  # State management helpers
├── context-manager.enforcer.ts     # Shared context loading
├── incremental-validator.enforcer.ts  # Changed-files-only analysis
├── metrics-tracker.enforcer.ts     # Token/cost tracking
├── retry-strategy.enforcer.ts      # Gate retry logic
├── review-depth.enforcer.ts        # Review scope calculator
├── gate-summary-aggregator.enforcer.ts  # Aggregates findings across gates
├── lint-gate.enforcer.ts           # ESLint result parsing
├── typecheck-gate.enforcer.ts      # tsc output parsing
├── framework-rules-gate.enforcer.ts   # Copilot instruction checks
├── circular-deps-gate.enforcer.ts  # Madge cycle detection
├── import-boundary-gate.enforcer.ts   # Module boundary validation
├── security-gate.enforcer.ts       # OWASP detection helpers
├── security-specialist.enforcer.ts # Hardcoded secret detection
├── constants/                      # Shared rule constants
├── patterns/                       # Canonical code pattern examples
│   ├── sdlc-g2-rn-developer.patterns.ts
│   ├── framework-rules.patterns.ts
│   ├── performance.patterns.ts
│   ├── accessibility.patterns.tsx
│   └── test.patterns.ts
├── schemas/                        # JSON schemas for artifacts
│   ├── pipeline-state.schema.json
│   ├── change-manifest.schema.json
│   └── gate-result.schema.json
├── templates/                      # Markdown/PlantUML templates
│   ├── checkpoint.template.md
│   ├── feature-plan.template.md
│   ├── test-strategy.template.md
│   ├── change-summary.template.md
│   ├── change-area-map.template.md
│   ├── module-diagram.puml
│   ├── sequence-diagram.puml
│   └── redux-diagram.puml
└── scripts/                        # Shell scripts for gate execution
    ├── run-change-detect.sh
    ├── run-lint.sh
    ├── run-typecheck.sh
    ├── run-bundle-size.sh
    └── run-circular-deps.sh
```

---

## Pipeline Configuration (`pipeline-config.yaml`)

Key settings:

| Setting | Value | Description |
|---------|-------|-------------|
| `version` | `2.5.0` | Pipeline config version |
| `optimization.generate_in_depth_reports` | `false` | Compact mode — saves tokens |
| `optimization.incremental_mode.enabled` | `true` | Analyze only changed files + dependents |
| `optimization.structured_reporting.enabled` | `true` | JSON summaries instead of markdown parsing |
| `performance_budgets.bundle.warn_delta_kb` | `50 KB` | Bundle size warning threshold |
| `performance_budgets.bundle.fail_delta_kb` | `100 KB` | Bundle size blocking threshold |
| `performance_budgets.startup.cold_start_max_ms` | `2000 ms` | Cold start advisory |
| `performance_budgets.startup.tti_max_ms` | `1500 ms` | TTI advisory |
| `optimization.prompt_caching.enabled` | `true` | Cache high-reuse context (10× cost reduction on reads) |
| `input.jira.enabled` | `true` | Fetch issue details from Jira automatically |

---

## Model Tiers

| Model | Used For | Cost Profile |
|-------|----------|--------------|
| Claude Sonnet 4.6 | Orchestrator, implementation, review, security, architecture | High quality, higher cost |
| Claude Haiku 4.5 | Change detector, test executor, dashboard generator, release | Fast, lower cost |
| GPT-5 mini | Lint, typecheck, circular deps, API contract, dependency audit | Lightweight parsing |
| Gemini 3 Flash | Framework rules, observability, performance, accessibility | Rule-checklist audit |

---

## Pipeline Output Structure

All gate outputs land in `pipeline-output/` (gitignored):

```
pipeline-output/
├── design-spec.md                  # Extracted from Figma/screenshot
├── pipeline-summary.json           # Structured cross-gate summary
├── findings-summary.json           # Top issues by severity
├── change-manifest.json            # Changed files list
├── 00-requirements/
│   ├── problem-spec.md
│   └── arch-drift-report.md
├── 01-plan/
│   ├── feature-plan.md
│   ├── requirements-traceability.md
│   └── sequence-diagrams.md
├── 02-implementation/
│   └── implementation-manifest.md
├── 03-quality/
│   └── eslint-raw.json
├── 06-testing/
│   ├── test-strategy.md
│   └── contract-test-report.md
├── 07-audits/
│   ├── performance-report.md
│   ├── accessibility-report.md
│   ├── dependency-report.md
│   └── bundle-baseline.json
└── 08-reports/
    ├── pipeline-dashboard.md
    ├── release-readiness-report.md
    └── meta-learning-report.md
```

---

## Security Policies

| Rule | Enforcement |
|------|-------------|
| No secrets in source code | G2.5 blocks on hardcoded secrets |
| Auth tokens via `react-native-keychain` only | G2.5 detects AsyncStorage/MMKV token storage |
| `crypto.getRandomValues()` for security-sensitive randomness (never `Math.random()`) | G2.5 detects `Math.random()` in security paths |
| No MPIN/PIN via navigation params | G2.5 detects sensitive data in route params |
| No PII in analytics events | G2.8 checks analytics properties |
| No Critical/High npm vulnerabilities | G7 blocks release |
| All user input validated before dispatch | G2.5 checks for unvalidated input |

---

## Continuous Learning

The `sdlc-g8-meta-learner` agent closes the feedback loop:

1. After every completed run it reads `pipeline-summary.json` and `findings-summary.json`
2. Identifies recurring violation patterns (same rule failing across files)
3. Directly edits `.github/` instruction and agent files to encode the new rule
4. Writes a run summary to `/memories/repo/pipeline-metrics.md`

This means the pipeline gets smarter with every feature delivered.

---

## Contributing to This Pipeline

To add a new gate:
1. Create `agents/<gate-id>.agent.md` with the standard frontmatter schema
2. Add the gate block to `pipeline-config.yaml` under `gates:` and `execution_flow:`
3. Add an entry to `instructions/pipeline-reference.instructions.md`
4. Update this README

> ⚠️ **Critical:** Agent spec changes without a matching `pipeline-config.yaml` update are silently ignored at runtime. Always update both in the same edit session.

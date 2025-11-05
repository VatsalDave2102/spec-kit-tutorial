# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]
**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
-->

**Language/Version**: TypeScript 5+ with Next.js 15+ App Router  
**Primary Dependencies**: React 18+, Tailwind CSS, next/image, next/font  
**Storage**: [if applicable, e.g., PostgreSQL, MongoDB, file-based or N/A]  
**Testing**: Jest + React Testing Library (unit), Playwright (E2E)  
**Target Platform**: Web (SSR/SSG with client-side hydration)
**Project Type**: Next.js web application with App Router architecture  
**Performance Goals**: Core Web Vitals compliance (LCP <2.5s, FID <100ms, CLS <0.1)  
**Constraints**: WCAG 2.1 AA accessibility, mobile-first responsive design  
**Scale/Scope**: [domain-specific, e.g., 10k users, component library size, feature complexity or NEEDS CLARIFICATION]

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

**Component-First Architecture**: ✅ Feature components designed as self-contained, server-first modules
**Clean Code & Modularity**: ✅ Single responsibility, proper naming, max function/component limits enforced  
**Next.js Best Practices**: ✅ App Router patterns, proper use of Server/Client Components, SEO metadata
**Type Safety & Validation**: ✅ TypeScript interfaces defined, no 'any' types, runtime validation planned
**Performance & Accessibility**: ✅ Core Web Vitals targets set, WCAG 2.1 AA compliance verified

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)
<!--
  Next.js App Router structure aligned with constitution principles.
  All components must follow component-first architecture and modularity principles.
-->

```text
app/
├── (feature-name)/          # Route group for feature
│   ├── components/          # Feature-specific components
│   ├── page.tsx            # Main page component (Server Component by default)
│   ├── loading.tsx         # Loading UI component
│   ├── error.tsx           # Error boundary component
│   └── not-found.tsx       # 404 page component
├── api/                    # API routes (if needed)
└── globals.css             # Global styles

components/
├── ui/                     # Reusable UI components
├── forms/                  # Form components with validation
└── common/                 # Shared business components

lib/
├── types/                  # TypeScript interfaces and types
├── utils/                  # Utility functions
├── hooks/                  # Custom React hooks
└── validations/            # Input validation schemas

tests/
├── components/             # Component unit tests
├── pages/                  # Page integration tests
├── e2e/                    # End-to-end tests (Playwright)
└── utils/                  # Test utilities and fixtures
│   ├── components/
│   ├── pages/
│   └── services/
└── tests/

# [REMOVE IF UNUSED] Option 3: Mobile + API (when "iOS/Android" detected)
api/
└── [same as backend above]

ios/ or android/
└── [platform-specific structure: feature modules, UI flows, platform tests]
```

**Structure Decision**: [Document the selected structure and reference the real
directories captured above]

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |

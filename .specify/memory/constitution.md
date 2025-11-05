<!--
Sync Impact Report:
- Version change: new (initial) → 1.0.0
- Added sections: All core principles established for Next.js development
- Modified principles: N/A (initial creation)
- Templates requiring updates: 
  ✅ .specify/templates/plan-template.md - Updated technical context, constitution check, source structure
  ✅ .specify/templates/tasks-template.md - Updated path conventions, setup tasks, and implementation patterns
  ⚠ .specify/templates/spec-template.md - No changes needed (user story focused)
  ⚠ .specify/templates/checklist-template.md - No changes needed (generic structure)
  ⚠ .specify/templates/agent-file-template.md - No changes needed (not examined)
- Follow-up TODOs: None
-->

# Spec-Kit Tutorial Constitution

## Core Principles

### I. Component-First Architecture
Every feature must be built as reusable, self-contained components following Next.js App Router patterns. Components MUST be:
- Server Components by default (use 'use client' only when necessary)
- Properly typed with TypeScript interfaces
- Independently testable with clear props contracts
- Documented with JSDoc comments explaining purpose and usage

**Rationale**: Component-first design ensures modularity, reusability, and maintainability while leveraging Next.js's server-side rendering capabilities for optimal performance.

### II. Clean Code & Modularity (NON-NEGOTIABLE)
All code MUST follow strict modularity principles:
- Single Responsibility Principle: Each function/component has one clear purpose
- Consistent naming conventions using camelCase for variables/functions, PascalCase for components
- Maximum function length of 20 lines, maximum component length of 100 lines
- No duplicate code - extract shared logic into custom hooks or utility functions
- Proper separation of concerns: UI logic, business logic, and data fetching clearly separated

**Rationale**: Clean, modular code is essential for maintainability, debugging, and team collaboration. These constraints force developers to think critically about code organization.

### III. Next.js Best Practices Compliance
All development MUST adhere to Next.js App Router best practices:
- Use Server Components for data fetching and static content
- Client Components only for interactivity (forms, user events, browser APIs)
- Proper use of loading.tsx, error.tsx, and not-found.tsx files
- Optimize images using next/image with proper sizing and lazy loading
- Implement proper SEO with metadata API
- Use Next.js built-in optimization features (fonts, scripts, etc.)

**Rationale**: Following Next.js conventions ensures optimal performance, SEO, and developer experience while maintaining consistency with the framework's intended usage patterns.

### IV. Type Safety & Validation
TypeScript MUST be used throughout with strict type checking:
- No 'any' types allowed without explicit justification and TODO comment
- All API responses and form data must have defined interfaces
- Props interfaces must be exported for reusability
- Runtime validation for user inputs using appropriate validation libraries
- Proper error boundary implementation for graceful error handling

**Rationale**: Type safety prevents runtime errors, improves developer experience, and serves as living documentation for component contracts and data structures.

### V. Performance & Accessibility First
Every component and page MUST meet performance and accessibility standards:
- Core Web Vitals must pass (LCP < 2.5s, FID < 100ms, CLS < 0.1)
- WCAG 2.1 AA compliance for all interactive elements
- Proper semantic HTML structure with appropriate ARIA labels
- Keyboard navigation support for all interactive components
- Color contrast ratios must meet accessibility standards
- Progressive enhancement principles applied

**Rationale**: Performance and accessibility are not optional features but fundamental requirements for modern web applications that serve all users effectively.

## Technology Standards

**Framework**: Next.js App Router (version 15+) with React Server Components
**Language**: TypeScript with strict mode enabled
**Styling**: Tailwind CSS with custom design system components
**Testing**: Jest + React Testing Library for unit tests, Playwright for E2E
**Linting**: ESLint with Next.js recommended config + custom accessibility rules
**Formatting**: Prettier with consistent configuration
**Package Manager**: npm with exact version locking

## Development Workflow

**Code Review Requirements**:
- All code must pass TypeScript compilation without errors
- ESLint must pass with zero warnings
- Component tests must achieve >90% coverage
- Accessibility audit must pass for all new components
- Performance budget must not be exceeded (bundle size, runtime metrics)

**Feature Development Process**:
1. Specification creation with user stories and acceptance criteria
2. Component design with type interfaces and API contracts
3. Test-driven development: write tests first, then implementation
4. Code review focusing on principles compliance
5. Integration testing and performance validation

## Governance

This constitution supersedes all other development practices and style guides. All pull requests must demonstrate compliance with these principles. When principles conflict with external requirements, exceptions must be documented with clear rationale and time-bound remediation plans.

Complexity that violates these principles must be explicitly justified with business case documentation. Use this constitution as the primary reference for all development decisions and code review criteria.

**Version**: 1.0.0 | **Ratified**: 2025-11-05 | **Last Amended**: 2025-11-05

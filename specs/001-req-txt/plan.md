
# Implementation Plan: Project Management Platform

**Branch**: `[001-req-txt]` | **Date**: 2025-09-30 | **Spec**: [/specs/001-req-txt/spec.md](/specs/001-req-txt/spec.md)
**Input**: Feature specification from `/specs/001-req-txt/spec.md`

## Execution Flow (/plan command scope)
```
1. Load feature spec from Input path
   → If not found: ERROR "No feature spec at {path}"
2. Fill Technical Context (scan for NEEDS CLARIFICATION)
   → Detect Project Type from file system structure or context (web=frontend+backend, mobile=app+api)
   → Set Structure Decision based on project type
3. Fill the Constitution Check section based on the content of the constitution document.
4. Evaluate Constitution Check section below
   → If violations exist: Document in Complexity Tracking
   → If no justification possible: ERROR "Simplify approach first"
   → Update Progress Tracking: Initial Constitution Check
5. Execute Phase 0 → research.md
   → If NEEDS CLARIFICATION remain: ERROR "Resolve unknowns"
6. Execute Phase 1 → contracts, data-model.md, quickstart.md, agent-specific template file (e.g., `CLAUDE.md` for Claude Code, `.github/copilot-instructions.md` for GitHub Copilot, `GEMINI.md` for Gemini CLI, `QWEN.md` for Qwen Code or `AGENTS.md` for opencode).
7. Re-evaluate Constitution Check section
   → If new violations: Refactor design, return to Phase 1
   → Update Progress Tracking: Post-Design Constitution Check
8. Plan Phase 2 → Describe task generation approach (DO NOT create tasks.md)
9. STOP - Ready for /tasks command
```

**IMPORTANT**: The /plan command STOPS at step 7. Phases 2-4 are executed by other commands:
- Phase 2: /tasks command creates tasks.md
- Phase 3-4: Implementation execution (manual or via tools)

## Summary
[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context
**Language/Version**: Python 3.11+
**Primary Dependencies**: FastAPI, Vue.js, MySQL
**Storage**: MySQL 8.0+
**Testing**: pytest, Jest
**Target Platform**: Web application (Linux server + web browser)
**Project Type**: Web application (frontend + backend)
**Performance Goals**: Responsive UI with drag-and-drop, scales up to 100 tasks per project
**Constraints**: Toast notifications for errors, explicit save for data persistence, last-write-wins concurrency
**Scale/Scope**: 5 predefined users, 3+ projects, 5-15 tasks per project, kanban board interface

## Constitution Check
*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### Core Principles Check
- **Test-First Principle**: ✅ Will implement TDD with pytest/Jest
- **Modular Design**: ✅ Clear separation between frontend (Vue) and backend (FastAPI)
- **Observability**: ✅ Planned error handling with toast notifications
- **Performance**: ✅ Responsive UI design with 100 tasks per project limit
- **Simplicity**: ✅ Minimal authentication, explicit save pattern

### Architecture Compliance
- **Separation of Concerns**: ✅ Frontend handles UI, backend handles data/logic
- **Data Management**: ✅ MySQL for persistence with explicit save pattern
- **User Experience**: ✅ Drag-and-drop interface with visual feedback
- **Error Handling**: ✅ Toast notifications for invalid actions
- **Concurrency**: ✅ Last-write-wins approach for simplicity

## Project Structure

### Documentation (this feature)
```
specs/[###-feature]/
├── plan.md              # This file (/plan command output)
├── research.md          # Phase 0 output (/plan command)
├── data-model.md        # Phase 1 output (/plan command)
├── quickstart.md        # Phase 1 output (/plan command)
├── contracts/           # Phase 1 output (/plan command)
└── tasks.md             # Phase 2 output (/tasks command - NOT created by /plan)
```

### Source Code (repository root)
```
backend/
├── src/
│   ├── models/          # Database models (User, Project, Task, Comment)
│   ├── services/        # Business logic and data operations
│   ├── api/             # FastAPI endpoints and routers
│   └── config/          # Database configuration, settings
├── tests/
│   ├── contract/        # API contract tests
│   ├── integration/     # Integration tests
│   └── unit/            # Unit tests
└── requirements.txt    # Python dependencies

frontend/
├── src/
│   ├── components/      # Vue components (UserSelect, KanbanBoard, TaskCard)
│   ├── pages/          # Vue pages (ProjectList, KanbanView)
│   ├── services/       # API client services
│   ├── stores/         # State management (Pinia)
│   └── utils/          # Utility functions
├── tests/
│   ├── unit/           # Component unit tests
│   └── e2e/           # End-to-end tests
└── package.json        # Node.js dependencies

database/
├── schemas/            # Database schema files
├── seeds/             # Sample data seeds
└── migrations/        # Database migrations

docs/
├── api.md             # API documentation
└── deployment.md      # Deployment instructions
```

**Structure Decision**: Web application with clear separation between backend (FastAPI + MySQL) and frontend (Vue.js). Backend handles data persistence and business logic, frontend handles user interface and interactions. Database layer separate for maintainability.

## Phase 0: Outline & Research
1. **Extract unknowns from Technical Context** above:
   - For each NEEDS CLARIFICATION → research task
   - For each dependency → best practices task
   - For each integration → patterns task

2. **Generate and dispatch research agents**:
   ```
   For each unknown in Technical Context:
     Task: "Research {unknown} for {feature context}"
   For each technology choice:
     Task: "Find best practices for {tech} in {domain}"
   ```

3. **Consolidate findings** in `research.md` using format:
   - Decision: [what was chosen]
   - Rationale: [why chosen]
   - Alternatives considered: [what else evaluated]

**Output**: research.md with all NEEDS CLARIFICATION resolved

## Phase 1: Design & Contracts
*Prerequisites: research.md complete*

1. **Extract entities from feature spec** → `data-model.md`:
   - Entity name, fields, relationships
   - Validation rules from requirements
   - State transitions if applicable

2. **Generate API contracts** from functional requirements:
   - For each user action → endpoint
   - Use standard REST/GraphQL patterns
   - Output OpenAPI/GraphQL schema to `/contracts/`

3. **Generate contract tests** from contracts:
   - One test file per endpoint
   - Assert request/response schemas
   - Tests must fail (no implementation yet)

4. **Extract test scenarios** from user stories:
   - Each story → integration test scenario
   - Quickstart test = story validation steps

5. **Update agent file incrementally** (O(1) operation):
   - Run `.specify/scripts/bash/update-agent-context.sh claude`
     **IMPORTANT**: Execute it exactly as specified above. Do not add or remove any arguments.
   - If exists: Add only NEW tech from current plan
   - Preserve manual additions between markers
   - Update recent changes (keep last 3)
   - Keep under 150 lines for token efficiency
   - Output to repository root

**Output**: data-model.md, /contracts/*, failing tests, quickstart.md, agent-specific file

## Phase 2: Task Planning Approach
*This section describes what the /tasks command will do - DO NOT execute during /plan*

**Task Generation Strategy**:
- Load `.specify/templates/tasks-template.md` as base
- Generate tasks from Phase 1 design docs (contracts, data model, quickstart)
- Each API contract → contract test task [P]
- Each data entity → model creation task [P]
- Each user story → integration test task
- Frontend component implementation tasks
- Database setup and migration tasks
- Testing and validation tasks

**Ordering Strategy**:
- TDD order: Tests before implementation
- Dependency order: Models → API → Frontend
- Mark [P] for parallel execution (independent files)
- Database setup first, then backend, then frontend
- Integration tasks last

**Estimated Output**: 25-30 numbered, ordered tasks in tasks.md covering:
1. Database setup and models
2. Backend API implementation and testing
3. Frontend component development
4. Integration and end-to-end testing
5. Validation and deployment preparation

**IMPORTANT**: This phase is executed by the /tasks command, NOT by /plan

## Phase 3+: Future Implementation
*These phases are beyond the scope of the /plan command*

**Phase 3**: Task execution (/tasks command creates tasks.md)  
**Phase 4**: Implementation (execute tasks.md following constitutional principles)  
**Phase 5**: Validation (run tests, execute quickstart.md, performance validation)

## Complexity Tracking
*Fill ONLY if Constitution Check has violations that must be justified*

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |


## Progress Tracking
*This checklist is updated during execution flow*

**Phase Status**:
- [x] Phase 0: Research complete (/plan command)
- [x] Phase 1: Design complete (/plan command)
- [x] Phase 2: Task planning complete (/plan command - describe approach only)
- [ ] Phase 3: Tasks generated (/tasks command)
- [ ] Phase 4: Implementation complete
- [ ] Phase 5: Validation passed

**Gate Status**:
- [x] Initial Constitution Check: PASS
- [x] Post-Design Constitution Check: PASS
- [x] All NEEDS CLARIFICATION resolved
- [x] Complexity deviations documented

---
*Based on Constitution v2.1.1 - See `/memory/constitution.md`*

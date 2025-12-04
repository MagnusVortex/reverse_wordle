# Documentation Guidelines

This document captures the complete documentation structure and conventions established for this project. Reference this when setting up or updating documentation.

## Documentation Hierarchy

The documentation follows a hierarchical structure:

1. **Abstract** → High-level project goal and constraints
2. **Requirements & Priorities** → Evolving requirements and decision priorities
3. **Architecture** → Non-technical component breakdown and interactions
4. **Component Specifications** → Detailed technical specs per component
5. **Feature Documentation** → Individual component features
6. **Cross-Component Features** → Features spanning multiple components
7. **Interaction Documents** → API contracts and shared models between components
8. **Project Status** → Development tracking

## File Structure

### Core Documents
- `docs/abstract.md` - Project goal, vision, basic needs/wants/don't needs
- `docs/requirements-and-priorities.md` - Requirements and decision priorities
- `docs/architecture.md` - High-level component breakdown (non-technical)
- `docs/project-status.md` - Current development phases and progress

### Component Documentation
- `docs/{component}/{component}-spec.md` - Component specification
- `docs/{component}/features/{phase}.{step-description}.md` - Individual component features

### Cross-Component Documentation
- `docs/feature-plans/{phase}.{step-description}.md` - Cross-component feature plans
- `docs/interactions/{component1}-{component2}.md` - Component interaction contracts

### Configuration
- `.cursorrules` - Short reference file with document map and mandates

## Document Relationships

### Component Specs
- Reference: Requirements & Priorities (for requirements and priorities)
- Referenced by: Architecture, Project Status

### Architecture
- References: Component specs, Interaction documents
- Referenced by: Abstract (serves abstract goals)

### Project Status
- References: Component specs, Feature docs (`docs/{component}/features/...`), Cross-component feature plans (`docs/feature-plans/...`)
- Tracks: Component development phases, feature development, blockers, risks, future work

### Interaction Documents
- Contain: API contracts, shared data models, integration testing strategy
- Referenced by: Architecture
- Created: When two components interact

## Document Contents

### Abstract (`docs/abstract.md`)
- Project goal
- Core concept
- Basic needs (must-haves)
- Basic wants (nice-to-haves)
- Don't needs (explicitly out of scope)
- Optional: Glossary/terminology if needed

### Requirements & Priorities (`docs/requirements-and-priorities.md`)
- Requirements (discovered through design sessions)
- Priorities (decision-making guidance, e.g., "Fast feedback over cheat prevention")
- Updated as design decisions are made

### Architecture (`docs/architecture.md`)
- Non-technical component descriptions
- Component interactions
- References to component specs and interaction docs
- Testing strategy section (integration opportunities, end-to-end testing sweet spots)

### Component Specification (`docs/{component}/{component}-spec.md`)
- Functional requirements
- Non-functional requirements
- Component-specific priorities
- Scoping restrictions
- Technology choices and rationale
- Component architecture (as developed)
- Usage (invocations, permissions, helper scripts)
- Testing strategy and conventions
- Code conventions (naming, file structure, style)

### Interaction Document (`docs/interactions/{component1}-{component2}.md`)
- Overview of interaction
- API endpoints (if applicable)
- Request/Response models
- Shared data models
- Data access patterns (if applicable)
- Integration testing strategy

### Feature Documentation (`docs/{component}/features/{phase}.{step-description}.md`)
- Individual component features
- Referenced by Project Status

### Cross-Component Feature Plans (`docs/feature-plans/{phase}.{step-description}.md`)
- Features spanning multiple components
- Referenced by Project Status
- Each component mentioned individually in the plan

### Project Status (`docs/project-status.md`)
- Current phase
- Component development status (initial phases)
- Cross-component features (mature phases)
- Blockers & risks
- Future work
- May delete component section once mature and transitioned to feature-based development

## Naming Conventions

### Feature Files
- Component features: `{phase}.{step-description}.md`
  - Example: `1.3-add-green-and-yellow-squares.md`
- Cross-component features: `{phase}.{step-description}.md`
  - Example: `1.3-add-green-and-yellow-squares.md`

### Interaction Documents
- Format: `{component1}-{component2}.md`
- Examples: `frontend-backend.md`, `backend-database.md`

### Component Specifications
- Format: `{component}-spec.md`
- Examples: `frontend-spec.md`, `backend-spec.md`

## Key Principles

### Maintenance
- **Delete, Don't Deprecate**: Remove obsolete information rather than marking as deprecated
- **No Versioning**: Out-of-date information must be updated as part of delivering the feature
- **Living Documentation**: Documents must be kept current as part of feature delivery

### Content Organization
- **Code Conventions**: Live in component specs (different technologies may have different conventions)
- **Testing**: Component testing in component specs, integration testing in interaction docs
- **Glossary**: If needed, belongs in abstract or architecture doc (not separate file)
- **Decision Tracking**: Priorities documented in Requirements & Priorities (no separate decision log for unmade decisions)

### Development Approach
- **Planning Phase First**: No coding until explicitly instructed
- **Test-Driven Development**: Write tests first, run to see failures, then implement
- **Documentation Updates**: Part of feature delivery, not separate task

## Cursor Rules Structure

The `.cursorrules` file should contain:
1. **Documentation Map**: List of all document types and their purposes
2. **Mandates**: Heavy-handed rules (e.g., "No Coding Yet", "Test-Driven Development")
3. **Context Gathering**: Step-by-step process for gathering context when working on features

The cursor rules should be short and reference other documents rather than containing detailed information.

## Project Status Evolution

1. **Initial Phase**: Track by component (Frontend, Backend, Database, etc.)
2. **Mature Phase**: Transition to feature-based tracking (cross-component features)
3. **Cleanup**: May delete component section once all component work is complete and development is fully feature-based

## Testing Documentation

- **Component Testing**: Documented in component specification
- **Integration Testing**: Documented in interaction documents
- **End-to-End Testing**: Described in architecture document (which integrations chain together, sweet spots)

## When to Create Documents

- **Component Specs**: Created when component is identified in architecture
- **Interaction Docs**: Created when two components are identified as interacting
- **Feature Docs**: Created when implementing a feature
- **Cross-Component Feature Plans**: Created when planning features spanning multiple components

Do not create documents prematurely - wait until the component/interaction/feature is actually being designed or implemented.


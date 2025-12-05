# Documentation Setup Prompt

Use this prompt to establish a structured living documentation system for a new project.

---

I want to try a new approach to context engineering in this project. I want to have a very structured set of living documentation that will make it very easy for an AI agent to gather the appropriate context window. The context flow will start with a cursor rules file, that will reference the structure, files in the structure, some lightweight instructions, and some heavy-handed mandates. I imagine much of the information in this initial prompt, especially the information earlier on, will be present in the cursor rules. I want the cursor rules to have very little information about the purpose of the project, but instead reference the abstract that contains that information. The cursor rules should be very short and to the point.

I want a highest-level abstract that summarizes the goal of the project, and some basic needs/wants/don't needs. Beyond that, I will want a document that maintains both the requirements as well as priorities that we will discover through future design sessions. When I say priorities, I mean things like "It's more important to have fast feedback than it is to prevent cheating" (which is purely an example, and not necessarily true). As we are presented with design decisions, we'll want to consider the list of priorities and as we make decisions we'll want to update the list of priorities.

Then I want to break that down into a high level (and notably non-technical) architecture design of the entire project - something that will break the breadth of the project into large components (things like front-end, database, backend - but not describing any technologies used). It should then reference specification documents for each component, as well as some documentation that describes the interaction between components (such as an API). The architecture design should serve the abstract and the list of priorities. It will be used to discern which components are involved in implementing a new feature, and will be used when planning those features.

Each component will have a detailed specification. The specification will identify functional and non-functional requirements as well as priorities, and contain scoping restrictions. It will then elaborate on the technologies chosen to fulfill these requirements (and why/what is gained by that choice). As the component gets built out, it will contain information on its architecture as well as its use (such as invocations, necessary permissions, helper scripts, etc).

I want to use test driven development - which is to say I want tests to be written first and ran so that we can see the failures, then development done so that the test suite passes. This will help build confidence.

Throughout development there will be a project status document that tracks each component: the phase(s) of development and steps within that phase that have been accomplished. This document must be kept up to date and will be referenced in the cursor rules.

## Document Structure Details

- **Feature Documentation**: Individual component features live in `docs/{component}/features/{phase}.{step-description}.md`
- **Cross-Component Features**: Features spanning multiple components live in `docs/feature-plans/{phase}.{step-description}.md`
- **Component Specifications**: Each component has its own specification file at `docs/{component}/{component}-spec.md`
- **Interaction Documents**: Shared concerns between two components live in `docs/interactions/{component1}-{component2}.md` (includes API contracts, shared data models, and integration testing)

## Document Relationships

- Component specs → Requirements & Priorities
- Architecture → Component specs
- Project Status → Component specs, individual feature docs, and cross-component feature plans
- Interaction docs are referenced from Architecture

## Key Principles

- **Delete, Don't Deprecate**: Remove obsolete information rather than marking as deprecated
- **No Versioning**: Out-of-date information must be updated as part of delivering the feature
- **Code Conventions**: Live in each component specification (since different technologies may be used per component)
- **Testing**: Component testing info in component specs, integration testing in interaction docs
- **Glossary/Terminology**: If needed, belongs in abstract or architecture doc
- **Project Status**: Tracks both component development (initial phases) and feature-based development (mature phases), may delete component section once mature

## Mandates

- Do not begin coding until explicitly instructed (project starts in planning/documentation phase)
- Test-driven development: tests first, see failures, then implement
- Documentation updates are part of feature delivery
- Follow component conventions as specified
- Reference appropriate documentation level when making changes

---

*This prompt can be customized for specific projects by adjusting the examples and adding project-specific requirements.*


<!-- Powered by BMAD™ Core -->

# Create Next Story Task

## Purpose

To identify the next logical story based on project progress and epic definitions, and then to prepare a comprehensive, self-contained, and actionable story file using the `Story Template`. This task ensures the story is enriched with all necessary technical context, requirements, and acceptance criteria, making it ready for efficient implementation by a Developer Agent with minimal need for additional research or finding its own context.

## SEQUENTIAL Task Execution (Do not proceed until current Task is complete)

### 0. Load Core Configuration and Check Workflow

- Load `{root}/core-config.yaml` from the project root
- If the file does not exist, HALT and inform the user: "core-config.yaml not found. This file is required for story creation. You can either: 1) Copy it from GITHUB bmad-core/core-config.yaml and configure it for your project OR 2) Run the BMad installer against your project to upgrade and add the file automatically. Please add and configure core-config.yaml before proceeding."
- Extract key configurations: `devStoryLocation`, `prd.*`, `architecture.*`, `workflow.*`

### 1. Identify Next Story for Preparation

#### 1.1 Locate Epic Files and Review Existing Stories

- Based on `prdSharded` from config, locate epic files (sharded location/pattern or monolithic PRD sections)
- If `devStoryLocation` has story files, load the highest `{epicNum}.{storyNum}.story.md` file
- **If highest story exists:**
  - Verify status is 'Done'. If not, alert user: "ALERT: Found incomplete story! File: {lastEpicNum}.{lastStoryNum}.story.md Status: [current status] You should fix this story first, but would you like to accept risk & override to create the next story in draft?"
  - If proceeding, select next sequential story in the current epic
  - If epic is complete, prompt user: "Epic {epicNum} Complete: All stories in Epic {epicNum} have been completed. Would you like to: 1) Begin Epic {epicNum + 1} with story 1 2) Select a specific story to work on 3) Cancel story creation"
  - **CRITICAL**: NEVER automatically skip to another epic. User MUST explicitly instruct which story to create.
- **If no story files exist:** The next story is ALWAYS 1.1 (first story of first epic)
- Announce the identified story to the user: "Identified next story for preparation: {epicNum}.{storyNum} - {Story Title}"

### 2. Gather Story Requirements and Previous Story Context

- Extract story requirements from the identified epic file
- **CRITICAL**: Load API specification document `{specification.apiSpecificationFile}`
- Execute `specification-traceability` task to ensure specification alignment
- If previous story exists, review Dev Agent Record sections for:
  - Completion Notes and Debug Log References
  - Implementation deviations and technical decisions
  - Challenges encountered and lessons learned
  - Specification compliance issues (if any)
- Extract relevant insights that inform the current story's preparation

### 3. Specification Traceability (CRITICAL - Execute First)

#### 3.1 Load API Specification

- Load API specification document (`{specification.apiSpecificationFile}`)
- Identify which specification sections apply to this story
- Map specification requirements to story acceptance criteria
- Validate epic dependencies (e.g., Epic 5 for API abstraction layer)

#### 3.2 Specification Reference Validation

- [ ] Story explicitly references API specification document
- [ ] Story references specific sections of the specification
- [ ] Story explains how specification requirements apply
- [ ] Story distinguishes between specification and architecture docs
- [ ] Acceptance criteria include API signature validation requirements
- [ ] Acceptance criteria include closure signature validation requirements
- [ ] Acceptance criteria include hook/modifier API requirements (if applicable)

**If specification references are missing:**
- Add explicit references to specification sections
- Document which specification features this story implements
- Add specification validation to acceptance criteria

#### 3.3 Epic Dependency Validation

- [ ] Prerequisite epics are identified
- [ ] Prerequisite epics are completed before dependent stories
- [ ] Epic dependencies are validated
- [ ] Missing epic stories are identified and tracked

**If dependencies are missing:**
- Identify prerequisite epics
- Block story creation if dependencies are missing
- Document dependency requirements

### 4. Gather Architecture Context

#### 4.1 Determine Architecture Reading Strategy

- **If `architectureVersion: >= v4` and `architectureSharded: true`**: Read `{architectureShardedLocation}/index.md` then follow structured reading order below
- **Else**: Use monolithic `architectureFile` for similar sections

**CRITICAL**: Architecture documents provide context, but API specification is the source of truth. If architecture and specification differ, prioritize specification.

#### 4.2 Read Architecture Documents Based on Story Type

**For ALL Stories:** tech-stack.md, unified-project-structure.md, coding-standards.md, testing-strategy.md

**For Backend/API Stories, additionally:** data-models.md, database-schema.md, backend-architecture.md, rest-api-spec.md, external-apis.md

**For Frontend/UI Stories, additionally:** frontend-architecture.md, components.md, core-workflows.md, data-models.md

**For Full-Stack Stories:** Read both Backend and Frontend sections above

#### 4.3 Extract Story-Specific Technical Details

Extract ONLY information directly relevant to implementing the current story. Do NOT invent new libraries, patterns, or standards not in the source documents.

Extract:

- Specific data models, schemas, or structures the story will use
- API endpoints the story must implement or consume
- Component specifications for UI elements in the story
- File paths and naming conventions for new code
- Testing requirements specific to the story's features
- Security or performance considerations affecting the story

ALWAYS cite source documents: `[Source: architecture/{filename}.md#{section}]`

### 5. Verify Project Structure Alignment

- Cross-reference story requirements with Project Structure Guide from `docs/architecture/unified-project-structure.md`
- Ensure file paths, component locations, or module names align with defined structures
- Document any structural conflicts in "Project Structure Notes" section within the story draft

### 6. Populate Story Template with Full Context

- Create new story file: `{devStoryLocation}/{epicNum}.{storyNum}.story.md` using Story Template
- Fill in basic story information: Title, Status (Draft), Story statement, Acceptance Criteria from Epic
- **`Specification References` section (CRITICAL - Add First):**
  - API Specification: `{specification.apiSpecificationFile}#section-name`
  - This story implements: [list of specification features]
  - Specification requirements covered: [list of requirements]
  - Traceability matrix: [map specification requirements to story ACs]
- **`Dev Notes` section (CRITICAL):**
  - CRITICAL: This section MUST contain ONLY information extracted from architecture documents and API specification. NEVER invent or assume technical details.
  - Include ALL relevant technical details from Steps 2-5, organized by category:
    - **Specification Requirements**: API signatures, closure signatures, hooks, modifiers [with specification references]
    - **Previous Story Insights**: Key learnings from previous story
    - **Data Models**: Specific schemas, validation rules, relationships [with source references]
    - **API Specifications**: Endpoint details, request/response formats, auth requirements [with source references]
    - **Component Specifications**: UI component details, props, state management [with source references]
    - **File Locations**: Exact paths where new code should be created based on project structure
    - **Testing Requirements**: Specific test cases or strategies from testing-strategy.md
    - **Technical Constraints**: Version requirements, performance considerations, security rules
  - Every technical detail MUST include its source reference: `[Source: {specification.apiSpecificationFile}#{section}]` or `[Source: architecture/{filename}.md#{section}]`
  - If information for a category is not found in the architecture docs or specification, explicitly state: "No specific guidance found"
- **`Tasks / Subtasks` section:**
  - Generate detailed, sequential list of technical tasks based ONLY on: Epic Requirements, Story AC, API Specification, Reviewed Architecture Information
  - Each task must reference relevant API specification or architecture documentation
  - Include API signature validation tasks based on specification requirements
  - Include unit testing as explicit subtasks based on the Testing Strategy
  - Link tasks to ACs where applicable (e.g., `Task 1 (AC: 1, 3)`)
- Add notes on project structure alignment or discrepancies found in Step 5
- Add notes on specification vs architecture alignment (if they differ, prioritize specification)

### 7. Story Draft Completion and Review

- Review all sections for completeness and accuracy
- Verify all source references are included for technical details (specification and architecture)
- Ensure tasks align with epic requirements, API specification, and architecture constraints
- Execute `{root}/tasks/execute-checklist` `{root}/checklists/specification-traceability-checklist` to validate specification traceability
- Execute `{root}/tasks/execute-checklist` `{root}/checklists/story-draft-checklist` to validate story completeness
- Update status to "Draft" and save the story file
- Provide summary to user including:
  - Story created: `{devStoryLocation}/{epicNum}.{storyNum}.story.md`
  - Status: Draft
  - Specification references included: [list of specification sections]
  - Key technical components included from API specification and architecture docs
  - Any deviations or conflicts noted between epic, specification, and architecture
  - Specification traceability checklist results
  - Story draft checklist results
  - Next steps: For Complex stories, suggest the user carefully review the story draft and also optionally have the PO run the task `{root}/tasks/validate-next-story`

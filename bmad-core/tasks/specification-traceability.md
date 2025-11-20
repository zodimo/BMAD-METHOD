<!-- Powered by BMAD™ Core -->

# Specification Traceability Task

Ensures that stories are created with proper traceability to API specification, linking story requirements to specification sections and validating that all specification requirements are covered.

## Purpose

To ensure that stories reference the API specification as the source of truth, preventing stories from being created based solely on architecture documents without specification alignment.

## Inputs

```yaml
required:
  - epic_file: '{prdShardedLocation}/epic-{n}*.md' # Epic file containing story requirements
  - story_requirements: {} # Story requirements from epic
  - specification_path: '{specification.apiSpecificationFile}' # API specification document
  - architecture_paths: [] # Architecture documents (for context, not source of truth)
```

## Prerequisites

- API specification document exists (`{specification.apiSpecificationFile}`)
- Epic file exists with story requirements
- Story is being created (not yet implemented)

## Traceability Process

### 1. Load Specification and Epic

- Load API specification document from configured path
- Load epic file to extract story requirements
- Identify which specification sections apply to this story
- Load architecture documents for context (but specification is source of truth)

### 2. Specification Reference Validation

**For the story being created:**

- [ ] Story explicitly references API specification document
- [ ] Story references specific sections of the specification
- [ ] Story explains how specification requirements apply
- [ ] Story distinguishes between specification and architecture docs

**If specification references are missing:**
- Add explicit references to specification sections
- Document which specification features this story implements
- Clarify relationship between specification and architecture

### 3. Acceptance Criteria Alignment

**For each acceptance criterion:**

- [ ] AC includes API signature validation requirements (if applicable)
- [ ] AC includes closure signature validation requirements (if applicable)
- [ ] AC includes hook/modifier API requirements (if applicable)
- [ ] AC references specific specification sections
- [ ] AC is testable against specification

**If ACs don't align with specification:**
- Add API signature validation to ACs
- Add closure signature validation to ACs
- Add hook/modifier API requirements to ACs
- Reference specific specification sections in ACs

### 4. Requirement Coverage Analysis

**Check specification coverage:**

- [ ] Story covers all relevant specification requirements for its scope
- [ ] No specification requirements are missing from story coverage
- [ ] Story scope aligns with specification scope
- [ ] Out-of-scope specification items are explicitly documented

**If requirements are missing:**
- Identify missing specification requirements
- Add them to story acceptance criteria
- Document why any requirements are out of scope

### 5. Epic Dependency Validation

**Check epic dependencies:**

- [ ] Prerequisite epics are identified (e.g., Epic 5 for API abstraction layer)
- [ ] Prerequisite epics are completed before dependent stories
- [ ] Epic dependencies are validated
- [ ] Missing epic stories are identified and tracked

**If dependencies are missing:**
- Identify prerequisite epics
- Validate that prerequisite epics are completed
- Block story creation if dependencies are missing

### 6. Traceability Matrix Creation

**Create traceability matrix:**

- [ ] Map specification requirements → story acceptance criteria
- [ ] Map story acceptance criteria → test cases (future)
- [ ] Document traceability in story file

**Traceability matrix format:**
```markdown
## Specification Traceability

| Specification Requirement | Story AC | Test Case |
| ------------------------- | -------- | --------- |
| `*gc.Context` type | AC-1 | Test-1 |
| `func()` closures | AC-2 | Test-2 |
| `UseState` hook | AC-3 | Test-3 |
```

## Output: Story Updates

Update the story file with:

1. **Specification References Section:**
```markdown
## Specification References

- API Specification: `{specification.apiSpecificationFile}#section-name`
- This story implements: [list of specification features]
- Specification requirements covered: [list of requirements]
```

2. **Updated Acceptance Criteria:**
- Add API signature validation requirements
- Add closure signature validation requirements
- Add hook/modifier API requirements
- Reference specification sections

3. **Traceability Matrix:**
- Map specification requirements to story ACs
- Document coverage gaps (if any)

## Integration with Story Creation

This task should be executed as part of the `create-next-story` task during story creation. The SM agent should:

1. Load API specification before creating story
2. Reference specification sections in story
3. Align acceptance criteria with specification requirements
4. Validate epic dependencies
5. Create traceability matrix

## Gate Decision Impact

**Story Creation Gate:**

- **BLOCKED** if:
  - Prerequisite epics are not completed
  - Specification references are missing
  - Critical specification requirements are not covered

- **NEEDS REVISION** if:
  - Some specification references are missing
  - ACs don't include specification validation
  - Traceability matrix is incomplete

- **READY** if:
  - All specification references present
  - ACs include specification validation
  - Traceability matrix complete
  - Epic dependencies validated

## Key Principles

- API specification is the source of truth (not architecture docs)
- Stories must reference specification sections explicitly
- Acceptance criteria must include specification validation
- Epic dependencies must be validated before story creation
- Traceability matrix enables compliance validation


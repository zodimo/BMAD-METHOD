<!-- Powered by BMAD™ Core -->

# Specification Traceability Checklist

This checklist ensures that stories are created with proper specification traceability, linking story requirements to API specification sections.

[[LLM: INITIALIZATION INSTRUCTIONS - SPECIFICATION TRACEABILITY VALIDATION

Before proceeding with this checklist, ensure you have access to:

1. The story document being validated
2. The API specification document (`{specification.apiSpecificationFile}`)
3. The parent epic context
4. Any related architecture documents

IMPORTANT: This checklist validates specification traceability during story creation.

VALIDATION PRINCIPLES:

1. Specification References - Story must reference API specification sections
2. Acceptance Criteria Alignment - ACs must include API signature validation
3. Requirement Coverage - All spec requirements must be covered by stories
4. Traceability Matrix - Clear mapping from spec to story to tests
5. Epic Dependencies - Prerequisite epics must be identified

REMEMBER: Stories must be traceable to the API specification. Without traceability, specification compliance cannot be validated.]]

## 1. SPECIFICATION REFERENCES

[[LLM: Verify that the story references the API specification:

1. Story explicitly references API specification document
2. Story references specific sections of the specification
3. Story explains how specification requirements apply
4. Story distinguishes between specification and architecture docs]]

- [ ] Story explicitly references API specification document (e.g., `docs/api-syntax.md`)
- [ ] Story references specific sections of the specification (e.g., `docs/api-syntax.md#section-name`)
- [ ] Story explains how specification requirements apply to this story
- [ ] Story distinguishes between API specification and architecture documentation
- [ ] Story identifies which specification features this story implements

## 2. ACCEPTANCE CRITERIA ALIGNMENT

[[LLM: Verify that acceptance criteria include specification validation:

1. ACs include API signature validation requirements
2. ACs include closure signature validation requirements
3. ACs include hook/modifier API requirements (if applicable)
4. ACs reference specific specification sections
5. ACs are testable against specification]]

- [ ] Acceptance criteria include API signature validation requirements
- [ ] Acceptance criteria include closure signature validation requirements
- [ ] Acceptance criteria include hook API requirements (if applicable, e.g., `UseState`, `UsePresenter`)
- [ ] Acceptance criteria include modifier API requirements (if applicable, e.g., `gc.Modifier.Padding()`)
- [ ] Acceptance criteria reference specific specification sections
- [ ] Acceptance criteria are testable against specification examples

## 3. REQUIREMENT COVERAGE

[[LLM: Verify that all specification requirements are covered:

1. Story covers all relevant specification requirements
2. No specification requirements are missing
3. Story scope aligns with specification scope
4. Out-of-scope items are explicitly documented]]

- [ ] Story covers all relevant specification requirements for its scope
- [ ] No specification requirements are missing from story coverage
- [ ] Story scope aligns with specification scope
- [ ] Out-of-scope specification items are explicitly documented
- [ ] Story identifies which specification features are NOT implemented (if any)

## 4. TRACEABILITY MATRIX

[[LLM: Verify that traceability is clear:

1. Clear mapping from specification → story → tests
2. Each specification requirement maps to story AC
3. Each story AC maps to test cases
4. Traceability is documented in story]]

- [ ] Clear mapping from specification requirements to story acceptance criteria
- [ ] Each specification requirement maps to at least one story AC
- [ ] Story documents traceability matrix (spec requirement → AC → test)
- [ ] Traceability is verifiable and auditable

## 5. EPIC DEPENDENCIES

[[LLM: Verify that epic dependencies are identified:

1. Prerequisite epics are identified
2. Epic dependencies are validated
3. Story sequencing accounts for dependencies
4. Missing epic stories are identified]]

- [ ] Prerequisite epics are identified (e.g., Epic 5 for API abstraction layer)
- [ ] Epic dependencies are validated before story creation
- [ ] Story sequencing accounts for epic dependencies
- [ ] Missing epic stories are identified and tracked
- [ ] Story cannot be created out of dependency order

## 6. SPECIFICATION VS ARCHITECTURE

[[LLM: Verify that specification and architecture are distinguished:

1. Story distinguishes between API specification and architecture
2. Story prioritizes specification over architecture when they differ
3. Story documents any conflicts between specification and architecture
4. Story follows specification as source of truth]]

- [ ] Story distinguishes between API specification and architecture documentation
- [ ] Story prioritizes API specification over architecture when they differ
- [ ] Story documents any conflicts between specification and architecture
- [ ] Story follows API specification as source of truth
- [ ] Story explains how architecture supports specification requirements

## VALIDATION RESULT

[[LLM: FINAL SPECIFICATION TRACEABILITY REPORT

Generate a concise traceability report:

1. Quick Summary
   - Traceability status: COMPLETE / INCOMPLETE / MISSING
   - Traceability score (1-10)
   - Critical gaps identified

2. Fill in the validation table with:
   - PASS: Requirements clearly met
   - PARTIAL: Some gaps but workable
   - FAIL: Critical traceability missing

3. Specific Issues (if any)
   - List concrete traceability gaps
   - Identify missing specification references
   - Document epic dependency issues

4. Story Readiness Impact
   - Can story be created without traceability?
   - What must be fixed before story creation?
   - What blocks story approval?

Be strict - specification traceability is critical for preventing API divergence.]]

| Category                          | Status | Issues |
| --------------------------------- | ------ | ------ |
| 1. Specification References       | _TBD_  |        |
| 2. Acceptance Criteria Alignment   | _TBD_  |        |
| 3. Requirement Coverage            | _TBD_  |        |
| 4. Traceability Matrix            | _TBD_  |        |
| 5. Epic Dependencies              | _TBD_  |        |
| 6. Specification vs Architecture  | _TBD_  |        |

**Final Assessment:**

- **COMPLETE**: Story has full specification traceability
- **INCOMPLETE**: Some traceability gaps that should be addressed
- **MISSING**: Critical traceability missing - story should not be created

**Story Readiness Impact:**

- **READY**: Story can be created with full traceability
- **NEEDS REVISION**: Story requires traceability updates before creation
- **BLOCKED**: Missing prerequisite epics or specification references block story creation


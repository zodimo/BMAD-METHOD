<!-- Powered by BMAD™ Core -->

# Specification Compliance Checklist

This checklist ensures that implementations match API specifications and that specification compliance is validated throughout the development lifecycle.

[[LLM: INITIALIZATION INSTRUCTIONS - SPECIFICATION COMPLIANCE VALIDATION

Before proceeding with this checklist, ensure you have access to:

1. The API specification document (`{specification.apiSpecificationFile}`)
2. The implementation code being reviewed
3. Any related architecture documents
4. Example code snippets from the specification

IMPORTANT: This checklist validates specification compliance during QA review.

VALIDATION PRINCIPLES:

1. API Contract Compliance - Function signatures must match specification exactly
2. Closure Signature Compliance - Closure signatures must match specification
3. Feature Coverage - All specified features must be implemented
4. Example Code Validation - Specification examples must compile and execute
5. Deviation Documentation - Any deviations must be explicitly documented

REMEMBER: The API specification is the source of truth. Implementation must match it unless deviations are explicitly documented and approved.]]

## 1. SPECIFICATION TRACEABILITY

[[LLM: Verify that the story and implementation can be traced back to the API specification:

1. Story references the API specification document
2. Story acceptance criteria include API signature validation requirements
3. Implementation can be mapped to specific specification sections
4. All specification requirements are covered by story acceptance criteria]]

- [ ] Story references API specification document (`{specification.apiSpecificationFile}`)
- [ ] Story acceptance criteria include API signature validation requirements
- [ ] Story acceptance criteria include closure signature validation requirements
- [ ] Story acceptance criteria include hook/modifier API requirements (if applicable)
- [ ] Implementation can be mapped to specific specification sections
- [ ] All relevant specification requirements are covered by story acceptance criteria

## 2. API SIGNATURE COMPLIANCE

[[LLM: Verify that function signatures match the specification exactly:

1. Context type matches specification (e.g., `*gc.Context` vs `*composer.Composer`)
2. Function names match specification
3. Parameter types match specification
4. Return types match specification
5. Method signatures match specification]]

- [ ] Context type matches specification (e.g., `*gc.Context`)
- [ ] Function names match specification exactly
- [ ] Parameter types match specification
- [ ] Return types match specification
- [ ] Method signatures match specification
- [ ] No additional parameters beyond specification

## 3. CLOSURE SIGNATURE COMPLIANCE

[[LLM: Verify that closure signatures match the specification:

1. Parameterless closures (`func()`) vs parameterized closures
2. Closure parameter types match specification
3. Closure return types match specification
4. Closure usage patterns match specification examples]]

- [ ] Closure signatures match specification (e.g., `func()` vs `func(c *composer.Composer)`)
- [ ] Closure parameter types match specification
- [ ] Closure return types match specification
- [ ] Closure usage patterns match specification examples
- [ ] No additional closure parameters beyond specification

## 4. FEATURE COVERAGE VALIDATION

[[LLM: Verify that all specified features are implemented:

1. All hooks specified are implemented (e.g., `UseState`, `UsePresenter`)
2. All modifier APIs specified are implemented
3. All component APIs specified are implemented
4. All utility functions specified are implemented
5. Missing features are explicitly documented]]

- [ ] All hooks specified are implemented (e.g., `UseState`, `UsePresenter`)
- [ ] All modifier APIs specified are implemented (e.g., `gc.Modifier.Padding()`)
- [ ] All component APIs specified are implemented
- [ ] All utility functions specified are implemented
- [ ] Missing features are explicitly documented with rationale

## 5. EXAMPLE CODE VALIDATION

[[LLM: Verify that specification examples compile and execute:

1. Specification examples compile without errors
2. Specification examples execute correctly
3. Specification examples produce expected behavior
4. Any compilation errors are documented and justified]]

- [ ] Specification examples compile without errors
- [ ] Specification examples execute correctly
- [ ] Specification examples produce expected behavior
- [ ] Any compilation errors are documented with justification
- [ ] Example code from specification is included in tests

## 6. DEVIATION DOCUMENTATION

[[LLM: Verify that any deviations from specification are documented:

1. Deviations are explicitly documented
2. Rationale for deviations is provided
3. Deviations are approved (if required)
4. Migration path is documented (if applicable)]]

- [ ] All deviations from specification are explicitly documented
- [ ] Rationale for each deviation is provided
- [ ] Deviations are approved by appropriate stakeholders (if required)
- [ ] Migration path from specification to implementation is documented (if applicable)
- [ ] Future alignment plan is documented (if applicable)

## 7. EPIC DEPENDENCY VALIDATION

[[LLM: Verify that prerequisite epics are completed:

1. Prerequisite epics are identified
2. Prerequisite epics are completed
3. Epic dependencies are validated
4. Missing epic stories are identified]]

- [ ] Prerequisite epics are identified (e.g., Epic 5 for API abstraction layer)
- [ ] Prerequisite epics are completed before dependent stories
- [ ] Epic dependencies are validated
- [ ] Missing epic stories are identified and tracked

## VALIDATION RESULT

[[LLM: FINAL SPECIFICATION COMPLIANCE REPORT

Generate a concise compliance report:

1. Quick Summary
   - Compliance status: COMPLIANT / NON-COMPLIANT / PARTIAL COMPLIANCE
   - Compliance score (1-10)
   - Critical gaps identified

2. Fill in the validation table with:
   - PASS: Requirements clearly met
   - PARTIAL: Some gaps but documented
   - FAIL: Critical non-compliance

3. Specific Issues (if any)
   - List concrete non-compliance issues
   - Document deviations with rationale
   - Identify missing features

4. Gate Decision Impact
   - How does non-compliance affect gate decision?
   - What must be fixed before PASS?
   - What can be waived with documentation?

Be strict - specification compliance is critical for developer experience and API consistency.]]

| Category                              | Status | Issues |
| ------------------------------------- | ------ | ------ |
| 1. Specification Traceability         | _TBD_  |        |
| 2. API Signature Compliance          | _TBD_  |        |
| 3. Closure Signature Compliance      | _TBD_  |        |
| 4. Feature Coverage Validation        | _TBD_  |        |
| 5. Example Code Validation            | _TBD_  |        |
| 6. Deviation Documentation            | _TBD_  |        |
| 7. Epic Dependency Validation         | _TBD_  |        |

**Final Assessment:**

- **COMPLIANT**: Implementation matches specification exactly
- **PARTIAL COMPLIANCE**: Some deviations documented and justified
- **NON-COMPLIANT**: Critical gaps that must be addressed

**Gate Decision Impact:**

- **PASS**: All compliance checks pass or deviations are documented and approved
- **CONCERNS**: Minor deviations documented, but may need future alignment
- **FAIL**: Critical non-compliance that blocks gate approval


<!-- Powered by BMAD™ Core -->

# API Contract Validation Task

Validates that implementation matches API specification by checking API signatures, closure signatures, and ensuring specification examples compile and execute.

## Purpose

To ensure that implementations match the API specification exactly, preventing API divergence that would prevent developers from using the implementation as specified.

## Inputs

```yaml
required:
  - story_id: '{epic}.{story}' # e.g., "1.3"
  - story_path: '{devStoryLocation}/{epic}.{story}.*.md'
  - specification_path: '{specification.apiSpecificationFile}'
  - implementation_paths: [] # Paths to implementation files
```

## Prerequisites

- API specification document exists (`{specification.apiSpecificationFile}`)
- Story file exists and is in "Review" status
- Implementation code exists

## Validation Process

### 1. Load Specification and Implementation

- Load API specification document from configured path
- Load story file to identify which specification sections apply
- Load implementation files referenced in story
- Identify example code snippets from specification

### 2. API Signature Validation

**For each API function in the specification:**

- [ ] Function name matches specification exactly
- [ ] Context type matches specification (e.g., `*gc.Context` vs `*composer.Composer`)
- [ ] Parameter types match specification
- [ ] Parameter order matches specification
- [ ] Return types match specification
- [ ] Method receiver types match specification (if applicable)

**Document mismatches:**
- List each function with signature mismatch
- Document expected vs actual signature
- Identify severity (critical vs minor)

### 3. Closure Signature Validation

**For each closure usage in the specification:**

- [ ] Closure signature matches specification (e.g., `func()` vs `func(c *composer.Composer)`)
- [ ] Closure parameter types match specification
- [ ] Closure return types match specification
- [ ] Closure usage patterns match specification examples

**Document mismatches:**
- List each closure usage with signature mismatch
- Document expected vs actual signature
- Identify impact on developer experience

### 4. Feature Coverage Validation

**Check for missing features:**

- [ ] All component APIs specified are implemented
- [ ] All utility functions specified are implemented

**Document missing features:**
- List each missing feature
- Identify which specification section requires it
- Assess impact on API completeness

### 5. Example Code Validation

**For each example code snippet in the specification:**

- [ ] Example code compiles without errors
- [ ] Example code executes correctly
- [ ] Example code produces expected behavior
- [ ] Example code matches implementation patterns

**If examples don't compile:**
- Document compilation errors
- Identify root cause (signature mismatch, missing features, etc.)
- Assess whether examples need updating or implementation needs fixing

### 6. Deviation Documentation Review

**Check for documented deviations:**

- [ ] All deviations from specification are explicitly documented
- [ ] Rationale for each deviation is provided
- [ ] Deviations are approved (if required by process)
- [ ] Migration path is documented (if applicable)

**If deviations exist:**
- Verify documentation completeness
- Assess whether deviations are justified
- Check if future alignment plan exists

## Output: API Contract Validation Report

Create a validation report in the story's QA Results section:

```markdown
### API Contract Validation

**Validation Date:** [Date]
**Specification:** [path to spec]
**Status:** COMPLIANT / NON-COMPLIANT / PARTIAL COMPLIANCE

#### API Signature Compliance
- [ ] All function signatures match specification
- [ ] Context type matches specification
- [ ] Parameter types match specification
- [ ] Return types match specification

**Issues Found:**
- [List any signature mismatches with expected vs actual]

#### Closure Signature Compliance
- [ ] All closure signatures match specification
- [ ] Closure usage patterns match specification

**Issues Found:**
- [List any closure signature mismatches]

#### Feature Coverage
- [ ] All hooks implemented
- [ ] All modifier APIs implemented
- [ ] All component APIs implemented

**Missing Features:**
- [List any missing features]

#### Example Code Validation
- [ ] Specification examples compile
- [ ] Specification examples execute correctly

**Compilation Errors:**
- [List any compilation errors]

#### Deviations
- [List any documented deviations with rationale]

**Gate Impact:**
- [How does non-compliance affect gate decision?]
```

## Gate Decision Impact

**Deterministic rules:**

1. **FAIL** if:
   - Critical API signature mismatches (context type, function names)
   - Missing critical features (hooks, modifiers) without documented rationale
   - Specification examples don't compile due to implementation issues

2. **CONCERNS** if:
   - Minor API signature mismatches
   - Missing non-critical features with documented rationale
   - Specification examples compile but behavior differs

3. **PASS** if:
   - All API signatures match specification
   - All features implemented
   - Specification examples compile and execute correctly
   - Any deviations are documented and approved

## Integration with QA Review

This task should be executed as part of the `review-story` task during QA review. The results should be included in:

1. Story QA Results section
2. QA Gate file (`top_issues` if non-compliance found)
3. Quality score calculation (deduct points for non-compliance)

## Key Principles

- API specification is the source of truth
- Implementation must match specification exactly unless deviations are documented
- Example code validation catches real-world usage issues
- Non-compliance must be explicitly documented and justified


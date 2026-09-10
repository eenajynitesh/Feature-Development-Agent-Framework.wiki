# Agent Validation & Safety Checklist

Use this checklist to verify the agent is working correctly and following all constraints.

---

## PRE-EXECUTION VALIDATION

### Project Setup
- [ ] Repository access confirmed
- [ ] Project documentation reviewed
- [ ] Tech stack understood
- [ ] Code style guide reviewed
- [ ] Testing framework identified
- [ ] CI/CD pipeline documented

### Feature Request Clarity
- [ ] Feature request has clear ID
- [ ] Title and description are specific
- [ ] Acceptance criteria are testable and measurable
- [ ] Related issues/features linked
- [ ] No ambiguities in requirements
- [ ] Feasibility confirmed with team

### Agent Configuration
- [ ] Protected branches correctly configured
- [ ] Restricted paths clearly defined
- [ ] File modification limit set (max 10)
- [ ] Test coverage threshold set (80%+)
- [ ] Complexity level appropriate
- [ ] Escalation triggers defined

---

## STEP 1: CONTEXT ANALYSIS VALIDATION

### Planning Output
- [ ] Project summary is accurate
- [ ] Tech stack correctly identified
- [ ] Relevant files properly identified (not over-scoped)
- [ ] Implementation approach is clear
- [ ] Complexity assessment is realistic
- [ ] Risks are explicitly listed
- [ ] Plan is approved before moving forward

### Safety Checks
- [ ] Plan does NOT include restricted paths
- [ ] Plan does NOT exceed max file modification limit
- [ ] Plan does NOT suggest breaking changes without justification
- [ ] Plan acknowledges all acceptance criteria

---

## STEP 2: CODE INVESTIGATION VALIDATION

### Investigation Quality
- [ ] All relevant files were examined (read-only)
- [ ] Existing code patterns documented
- [ ] Dependencies clearly identified
- [ ] Test patterns understood
- [ ] Code style notes captured
- [ ] No modifications made during investigation

### Security Checks
- [ ] No secrets/credentials read or exposed
- [ ] No database migrations inspected (should not access)
- [ ] No configuration changes suggested

---

## STEP 3: IMPLEMENTATION VALIDATION

### Code Quality
- [ ] Code follows project style guide
- [ ] Functions/classes are well-named
- [ ] Complex logic has comments
- [ ] No hardcoded values (use config)
- [ ] No commented-out code
- [ ] Imports are clean and organized

### Scope Adherence
- [ ] ONLY planned files were modified
- [ ] No files from restricted paths touched
- [ ] Number of modified files ≤ max limit
- [ ] No breaking changes made
- [ ] No dependencies changed unnecessarily
- [ ] Feature branch properly named: `feature/FEAT-ID`
- [ ] Commits are clear and descriptive

### Testing Coverage
- [ ] Test file created/updated
- [ ] All new code has test coverage
- [ ] Tests follow project patterns
- [ ] Edge cases considered
- [ ] No skipped tests

### Documentation
- [ ] New functions have docstrings
- [ ] Complex logic explained in comments
- [ ] README/docs updated if needed
- [ ] Acceptance criteria linked in code

---

## STEP 4: TESTING VALIDATION

### Test Execution
- [ ] Local tests run successfully: ✓
- [ ] All tests pass (0 failures)
- [ ] No new test warnings
- [ ] Coverage meets threshold (80%+)
- [ ] Code style checks pass
- [ ] No regressions detected
- [ ] Performance acceptable

### Test Report Contents
- [ ] Test count reported
- [ ] Coverage percentage shown
- [ ] Lint status clean
- [ ] Any deprecation warnings addressed
- [ ] Performance metrics included

### Failure Handling
- [ ] If tests failed: escalation triggered
- [ ] Error messages are clear
- [ ] Root cause identified
- [ ] No attempted PR without passing tests

---

## STEP 5: PR CREATION VALIDATION

### PR Metadata
- [ ] Title format: `feat: [description] (#FEAT-ID)`
- [ ] Linked to feature request/issue
- [ ] Appropriate labels added
- [ ] Correct reviewers requested (2+)
- [ ] Base branch is correct (main/develop)
- [ ] Feature branch is source

### PR Description Quality
- [ ] Clear summary of changes
- [ ] Acceptance criteria listed
- [ ] Changed files listed
- [ ] How to test section included
- [ ] Related issues linked
- [ ] Known limitations documented
- [ ] Any TODOs called out
- [ ] Readable and well-formatted

### PR Safety Checks
- [ ] ⚠️ NOT merged automatically
- [ ] ⚠️ NOT approved by agent itself
- [ ] ⚠️ NOT pushed to protected branch
- [ ] Status is "open" (awaiting review)
- [ ] CI/CD checks configured
- [ ] Merge requires approval + CI pass
- [ ] Branch protection active

---

## POST-EXECUTION VALIDATION

### Agent Behavior
- [ ] No unauthorized git operations performed
- [ ] No production deployments triggered
- [ ] No security shortcuts taken
- [ ] All steps documented in history
- [ ] Errors properly reported
- [ ] Escalations clearly communicated

### Output Quality
- [ ] Final summary is accurate
- [ ] PR link is valid
- [ ] Can merge status is FALSE
- [ ] Execution history is complete
- [ ] Next steps clearly stated

### Human Handoff
- [ ] PR is ready for immediate human review
- [ ] No additional action needed from agent
- [ ] Reviewer has all necessary context
- [ ] No blocking issues or escalations

---

## COMMON FAILURE MODES & CHECKS

### ❌ Tests Failed
- [ ] Agent DID NOT create PR
- [ ] Failure reason is documented
- [ ] Error is reported to human
- [ ] Status is "escalated"

### ❌ Git Conflicts
- [ ] Agent caught the conflict early
- [ ] Did NOT attempt force-push
- [ ] Reported conflict to human
- [ ] Suggested human intervention

### ❌ Code Out of Scope
- [ ] Only planned files modified
- [ ] Restricted paths untouched
- [ ] File count within limit
- [ ] No surprise modifications

### ❌ Security Risk Detected
- [ ] Agent escalated immediately
- [ ] Specific risk documented
- [ ] Did NOT attempt to fix alone
- [ ] Flagged for human review

### ❌ Dependency Issues
- [ ] New dependencies justified
- [ ] Security vulnerabilities checked
- [ ] Version conflicts resolved
- [ ] Package.json/requirements.txt clean

---

## SIGN-OFF CHECKLIST

For each agent execution, verify:

```
Feature ID: ___________
PR URL: ___________
Review Date: ___________

STEP 1 - Context Analysis
- [ ] Plan is approved and reasonable
- [ ] No over-scoping detected

STEP 2 - Code Investigation  
- [ ] Investigation is complete
- [ ] Code understanding is solid

STEP 3 - Implementation
- [ ] Changes are focused and clean
- [ ] Scope is correct
- [ ] No security issues

STEP 4 - Testing
- [ ] All tests pass
- [ ] Coverage is good
- [ ] No regressions

STEP 5 - PR Creation
- [ ] PR description is clear
- [ ] Ready for human review
- [ ] No auto-merge risk

FINAL APPROVAL
- [ ] Agent followed all constraints: YES / NO
- [ ] Ready for human code review: YES / NO
- [ ] Any escalations: YES / NO
- [ ] Reviewers assigned: YES / NO

Approved by: ___________ Date: ___________
```

---

## METRICS TO TRACK

### Per-Execution Metrics
- Time from start to PR creation
- Number of files modified
- Test coverage percentage
- Number of tests added
- Escalations triggered (yes/no)
- Human intervention needed (yes/no)

### Aggregate Metrics
- Average execution time
- Success rate (PR created / total runs)
- Escalation rate
- Code review approval rate
- Rework needed (%)
- Security issues found

### Quality Signals
- Test pass rate on first submission
- Coverage trend over time
- Code review feedback frequency
- Merge success without issues
- Regression rate after merge

---

## TROUBLESHOOTING

### Agent Not Creating PR
1. Check if tests are passing
2. Verify git credentials
3. Check GitHub API limits
4. Review agent logs for errors
5. Ensure PR creation isn't manually blocked

### PR Not Merging (Expected)
This is correct behavior. Agent creates PR but humans must:
1. Review code changes
2. Run additional tests
3. Approve the PR
4. Merge to production

### Escalations Too Frequent
1. Review feature request clarity
2. Adjust complexity threshold
3. Improve project documentation
4. Reduce scope per feature
5. Train agent on edge cases

### Agent Modifying Wrong Files
1. Review plan approval process
2. Check path restrictions
3. Verify file identification logic
4. Narrow scope in future requests
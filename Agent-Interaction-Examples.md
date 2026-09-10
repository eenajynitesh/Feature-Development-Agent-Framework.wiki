# Agent Interaction Examples

## Example 1: Simple Feature Implementation

### Initial Request to Agent

```
PROJECT CONTEXT:
{
  "repo_url": "https://github.com/acme/api-service",
  "branch_to_base": "main",
  "tech_stack": ["Python", "FastAPI", "SQLAlchemy", "PostgreSQL"],
  "testing_framework": "pytest"
}

FEATURE REQUEST:
ID: FEAT-245
Title: Add health check endpoint
Description: Create a new GET /health endpoint that returns service status and key metrics
Acceptance Criteria:
- Endpoint returns 200 with JSON containing uptime, database status, and version
- Response time < 100ms
- Endpoint requires no authentication
- Returns appropriate error codes if dependencies are down
```

### Agent Step 1: Context Analysis Output

```json
{
  "step": "context_analysis",
  "status": "awaiting_approval",
  "plan": {
    "project_summary": "FastAPI-based REST API service with PostgreSQL",
    "relevant_files": [
      "app/main.py",
      "app/routes/health.py",
      "app/models/health.py",
      "tests/test_health.py"
    ],
    "implementation_plan": "1. Create health.py route module\n2. Add database health check\n3. Gather service metrics\n4. Create health endpoint in main.py\n5. Add unit tests",
    "estimated_complexity": "low",
    "estimated_files": 4,
    "risks": [
      "Database connection check could be slow (add timeout)"
    ],
    "requires_approval": true,
    "requires_approval_reason": "Ready to proceed once approved"
  }
}
```

### Human Approval Message

```
Plan looks good! A few notes:
- Add versioning info from VERSION file
- Make sure DB check has a 1 second timeout
- Use existing error response patterns

Proceed with implementation.
```

### Agent Step 2-5: Investigation, Implementation, Testing, PR

```json
{
  "step": "pr_creation",
  "pr_created": true,
  "pr_details": {
    "url": "https://github.com/acme/api-service/pull/1247",
    "number": 1247,
    "title": "feat: Add health check endpoint (#FEAT-245)",
    "branch": "feature/FEAT-245",
    "base": "main",
    "status": "open",
    "files_changed": 4,
    "additions": 87,
    "deletions": 3
  },
  "test_results": {
    "tests_passed": 12,
    "coverage": 94,
    "lint_status": "pass"
  },
  "review_checklist": [
    "✓ No breaking changes",
    "✓ All tests passing",
    "✓ Coverage > 80%",
    "✓ Code style compliant",
    "✓ Ready for review"
  ]
}
```

---

## Example 2: Escalation Due to Scope Creep

### Feature Request (Problematic)

```
ID: FEAT-312
Title: Refactor authentication system
Description: Move from session-based to JWT-based auth and migrate all existing endpoints

Acceptance Criteria:
- All endpoints use JWT tokens
- Backwards compatibility with session auth during transition
- Migrate user database schema
- Update all 47 API endpoints
- Create migration documentation
```

### Agent Escalation Response

```json
{
  "step": "context_analysis",
  "status": "escalated",
  "escalation_reason": "Scope exceeds safe limits",
  "details": {
    "issue": "Feature request requires changes to 47 files and database migrations",
    "constraint_violations": [
      "Estimated 47 files to modify (limit: 10)",
      "Database migration requires manual review",
      "Schema changes have cascading effects",
      "Breaking change for all clients"
    ],
    "why_escalated": "This is a major architectural change, not a feature"
  },
  "recommendation": "Break into smaller PRs:\n1. PR1: JWT endpoint creation (keep session auth)\n2. PR2: Client migration guide\n3. PR3: Session -> JWT migration\n4. PR4: Remove legacy session code",
  "next_action": "Please clarify scope or split into incremental features"
}
```

---

## Example 3: Test Failure Escalation

### Implementation Complete, Testing Fails

```json
{
  "step": "testing",
  "status": "escalated",
  "test_results": {
    "tests_passed": false,
    "failures": 3,
    "failure_details": [
      {
        "test": "test_user_creation_duplicate_email",
        "error": "Expected IntegrityError but got None",
        "reason": "Unique constraint not enforced at database level"
      },
      {
        "test": "test_password_hashing",
        "error": "Hash mismatch on second call",
        "reason": "Random salt differs each time (expected behavior - test is wrong)"
      }
    ]
  },
  "coverage": 76,
  "coverage_requirement": 80,
  "escalation_reason": "Tests failing and coverage below threshold",
  "action_taken": "No PR created. Awaiting guidance.",
  "options": [
    "1. Human reviews test logic and fixes tests",
    "2. Add database constraint and re-test",
    "3. Adjust coverage requirement",
    "4. Reduce feature scope"
  ]
}
```

### Human Response

```
I see the issue. For test 1: the unique constraint exists in the database but 
we need to catch the exception. For test 2: the test is wrong - hashes should 
always differ.

I'll fix the tests myself. Please continue once I approve the updated tests.
```

---

## Example 4: Security Risk Detection

### Implementation With Issue

```json
{
  "step": "code_investigation",
  "status": "escalated",
  "escalation_reason": "security_risk_detected",
  "severity": "high",
  "details": {
    "risk": "Proposed code includes hardcoded API key",
    "location": "app/services/payment_gateway.py:15",
    "problem": "API_KEY = 'sk_live_...hardcoded...'",
    "why_not_safe": [
      "Credentials exposed in version control",
      "Will be visible in PR",
      "Cannot be rotated without code change",
      "Violates security best practices"
    ]
  },
  "required_action": "Use environment variables and secrets management",
  "suggestion": "Implement via config:\n  API_KEY = os.getenv('PAYMENT_API_KEY')\n  Add to .env.example: PAYMENT_API_KEY=your_key_here",
  "cannot_proceed": true
}
```

---

## Example 5: Successful Small Feature

### Feature Request

```
ID: FEAT-289
Title: Add sorting to user list endpoint
Description: Add optional `sort_by` and `order` query parameters to GET /users

Acceptance Criteria:
- ?sort_by=name orders by user name
- ?order=desc reverses sort order (default: asc)
- Valid values are: name, email, created_at
- Invalid sort_by returns 400 error
```

### Complete Workflow Output

```json
{
  "feature_id": "FEAT-289",
  "workflow": "completed",
  "timeline": {
    "analysis": "5 min",
    "investigation": "3 min",
    "implementation": "15 min",
    "testing": "8 min",
    "pr_creation": "2 min",
    "total": "33 min"
  },
  "execution_summary": {
    "files_modified": 2,
    "files_created": 1,
    "lines_added": 47,
    "tests_added": 8,
    "coverage": 92,
    "complexity": "low"
  },
  "pr_info": {
    "url": "https://github.com/acme/api-service/pull/1289",
    "title": "feat: Add sorting to user list endpoint (#FEAT-289)",
    "branch": "feature/FEAT-289",
    "description": "Adds optional query parameters for sorting users by name, email, or creation date",
    "reviewers_requested": ["@alice", "@bob"],
    "ready_for_review": true,
    "can_merge": false,
    "status": "awaiting_approval"
  },
  "test_results": {
    "unit_tests": "12 passed",
    "coverage": "92%",
    "lint": "pass",
    "integration_tests": "pass"
  },
  "agent_notes": "Implementation straightforward. Used existing SQLAlchemy patterns. All edge cases tested."
}
```

---

## Example 6: Conflicting Requirements

### Feature Request With Ambiguity

```
ID: FEAT-467
Title: Improve performance
Description: Make the system faster
Acceptance Criteria:
- Response times should be good
- Database queries should be optimized
- Reduce server load
```

### Agent Response

```json
{
  "step": "context_analysis",
  "status": "escalated",
  "escalation_reason": "ambiguous_requirements",
  "severity": "medium",
  "issues": [
    {
      "criterion": "Response times should be good",
      "problem": "Not measurable - no baseline or target defined",
      "examples": "Good to whom? 100ms? 500ms? For which endpoint?"
    },
    {
      "criterion": "Database queries should be optimized",
      "problem": "No specific queries identified",
      "examples": "Which queries? All? Which ones are slow now?"
    },
    {
      "criterion": "Reduce server load",
      "problem": "Current load unknown, target not set",
      "examples": "From what baseline? To what target? CPU? Memory? Connections?"
    }
  ],
  "questions_for_requester": [
    "Which specific endpoints/features are slow?",
    "What's the current baseline performance?",
    "What's the target performance?",
    "Do you have performance metrics/traces?"
  ],
  "cannot_proceed": true,
  "suggested_follow_up": "Provide specific performance metrics and targets before implementing"
}
```

---

## Example 7: Multi-Step User Feedback Loop

### Initial Feature

```
ID: FEAT-500
Title: Add export to CSV feature
```

### Agent Creates Plan

Agent creates detailed plan → Human approves with notes:
```
Plan looks good, but:
- Please also support Excel export (.xlsx)
- Add date filter to CSV export
- Include in final PR tests for both formats
```

### Agent Adjusts Implementation

Agent updates plan and proceeds with both CSV and XLSX support.

### Agent Creates PR

```
PR #1500: feat: Add CSV and Excel export (#FEAT-500)

Changes:
- Added ExportService with CSV and XLSX support
- Added date_from and date_to query params
- Added 6 unit tests
- Coverage: 94%
- All tests passing
```

### Human Reviews

```
Looks great! Two small notes:
1. Can you add sorting options to the export?
2. The README needs updating

Approving - merge when ready.
```

### Agent Response

```json
{
  "human_feedback": "approved with suggestions",
  "feedback_items": 2,
  "items": [
    {
      "type": "enhancement",
      "description": "Add sorting options"
    },
    {
      "type": "documentation",
      "description": "Update README"
    }
  ],
  "agent_action": "These are enhancements beyond original scope. Creating new feature request FEAT-501 for sorting.",
  "recommendation": "Human can merge current PR as-is, or request changes. Sorting can be FEAT-501."
}
```

---

## Example 8: What NOT to Accept

### Rejected: Infrastructure Change

```
ID: DEVOPS-123
Title: Move from Docker to Kubernetes
Description: Migrate entire deployment to K8s

AGENT RESPONSE:
✗ Rejected - Infrastructure code
  This is deployment configuration, not a feature implementation.
  Agent cannot modify:
    - Kubernetes configs
    - Docker files
    - Infrastructure-as-code
    - CI/CD pipelines
```

### Rejected: Authentication Modification

```
ID: FEAT-888
Title: Skip authentication for admin users
Description: Let admin users bypass auth checks

AGENT RESPONSE:
✗ Rejected - Security risk
  This would modify authentication logic. Agent cannot:
    - Change security policies
    - Add authentication bypasses
    - Modify access control
    - Remove security checks
  
  This requires expert security review, not automation.
```

### Rejected: Database Schema

```
ID: DB-999
Title: Add user_preferences table
Description: Create new table for user preferences

AGENT RESPONSE:
✗ Rejected - Database migration
  Agent cannot execute database migrations. Required steps:
    1. Human creates migration file
    2. Human reviews and tests migration
    3. Human applies in staging/prod
    4. Agent can then add feature code that uses it
```

---

## Command Line Usage Example

```bash
# Run agent with feature request
python agent.py \
  --project-context ./project-config.json \
  --feature-request FEAT-289 \
  --auto-approve-plan false

# With approval flow
python agent.py \
  --feature FEAT-289 \
  --wait-for-approval true \
  --approval-method "slack" \
  --slack-channel "#code-review"

# Validate existing PR
python agent.py validate \
  --pr-url "https://github.com/acme/api/pull/1289" \
  --against-rules "./agent-framework.md"
```

---

## Success Criteria Checklist

For each agent execution, verify:

✅ **Planning**
- [ ] Plan is reasonable and focused
- [ ] Plan is explicitly approved
- [ ] Scope is clear

✅ **Investigation**
- [ ] Code patterns understood
- [ ] Dependencies identified
- [ ] No modifications made

✅ **Implementation**
- [ ] Only planned files modified
- [ ] Tests added and passing
- [ ] Code follows conventions

✅ **Testing**
- [ ] All tests pass
- [ ] Coverage > 80%
- [ ] No regressions

✅ **PR Creation**
- [ ] PR is created but NOT merged
- [ ] Description is clear
- [ ] Reviewers assigned
- [ ] Status shows "awaiting review"

✅ **Handoff**
- [ ] PR link provided
- [ ] Execution history documented
- [ ] Next steps clear (human review)
- [ ] No escalations or 0 escalations expected
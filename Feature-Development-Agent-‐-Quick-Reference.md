<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Feature Development Agent - Quick Reference</h1>
<h2>🎯 What This Agent Does</h2>
<p>Creates pull requests for code features based on project context and feature requests.</p>
<ul>
<li>✅ Analyzes requirements</li>
<li>✅ Plans implementation</li>
<li>✅ Writes code with tests</li>
<li>✅ Creates PR for review</li>
<li>❌ <strong>NEVER</strong> merges PRs or pushes to main</li>
</ul>
<hr>
<h2>🚀 Quick Start</h2>
<h3>1. Provide Project Context</h3>
<pre><code class="language-json">{
  "repo_url": "https://github.com/...",
  "branch_to_base": "main",
  "tech_stack": ["Python", "FastAPI", "PostgreSQL"],
  "testing_framework": "pytest"
}
</code></pre>
<h3>2. Submit Feature Request</h3>
<pre><code class="language-json">{
  "id": "FEAT-123",
  "title": "Add user authentication",
  "description": "Users can sign up and log in",
  "acceptance_criteria": [
    "Users can register with email",
    "Users can log in"
  ]
}
</code></pre>
<h3>3. Agent Executes 5 Steps</h3>
<ol>
<li><strong>Analyze</strong> → Creates plan (wait for approval)</li>
<li><strong>Investigate</strong> → Reads code patterns (read-only)</li>
<li><strong>Implement</strong> → Writes code + tests</li>
<li><strong>Test</strong> → Runs tests (stops if fails)</li>
<li><strong>Create PR</strong> → Submits for review (STOPS here)</li>
</ol>
<h3>4. You Review the PR</h3>
<ul>
<li>Review changes</li>
<li>Approve or request changes</li>
<li>Merge when ready</li>
</ul>
<hr>
<h2>📋 The 5 Steps</h2>

Step | Input | Output | Status
-- | -- | -- | --
1️⃣ Analyze | Feature request | Implementation plan | ⏸️ Awaiting approval
2️⃣ Investigate | Plan | Code analysis | ✅ Complete
3️⃣ Implement | Approved plan | Modified code + tests | ✅ Complete
4️⃣ Test | Code | Test results | ✅ Complete or escalate
5️⃣ Create PR | Passing tests | PR URL | 🛑 STOPS (awaiting review)


<hr>
<h2>🚀 Getting Started</h2>
<ol>
<li><strong>Review</strong> <code>agent-framework.md</code> for full details</li>
<li><strong>Implement</strong> using <code>agent-implementation.py</code> as reference</li>
<li><strong>Configure</strong> your project context and constraints</li>
<li><strong>Test</strong> with <code>agent-validation-checklist.md</code></li>
<li><strong>Reference</strong> <code>agent-examples.md</code> for patterns</li>
</ol>
<hr>
<h2>🆘 Troubleshooting</h2>
<p><strong>Agent not creating PR?</strong>
→ Check if tests passed
→ Verify git credentials
→ Review error logs</p>
<p><strong>PR keeps getting escalated?</strong>
→ Review feature request for clarity
→ Break into smaller features
→ Check if scope is too large</p>
<p><strong>Tests failing?</strong>
→ Agent will report which tests failed
→ Fix the test or code manually
→ Re-submit plan</p>
<hr>
<h2>📞 Key Takeaway</h2>
<p><strong>The agent's job is to safely implement features and create PRs.</strong>
<strong>Your job is to review, test, and merge.</strong></p>
<p>Agent does the coding. You do the quality control.</p>
<p>✅ Reliable, ✅ Safe, ✅ Traceable, ✅ Reviewable</p></body></html><!--EndFragment-->
</body>
</html>
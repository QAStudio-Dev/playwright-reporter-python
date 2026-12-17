---
id: caller-pr-closed-for-learn-job
kind: false_positive
status: active
confidence: high
paths:
  - ".github/workflows/review.yml"
source:
  pr: 14
  head: 23c45bad40d8ae71047f8ad8bdbcf9d3b466f60e
  merged_at: 2026-12-17T17:35:54Z
summary: "closed on the caller pull_request trigger is intentional, not a missing job guard."
---

Do not flag .github/workflows/review.yml for listing closed among pull_request types when the caller job if does not also exclude action closed. closed stays on the caller so the reusable workflow learn job can run after merge. Analyze already gates with github.event.action != 'closed' inside the reusable workflow, so a close or merge cancels in-flight work without posting a new advisory review. Removing closed, or adding a caller-side action != closed guard that also skips the learn job, is a false positive.

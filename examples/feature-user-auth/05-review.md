---
agent: review
sequence: 5
references:
  - artifact: 01-spec.md
    sections: ["Functional Requirements", "Non-Functional Requirements"]
  - artifact: 04-test-spec.md
    sections: ["Test Coverage Matrix"]
summary: "Design review of the authentication feature covering correctness, security, performance, and test coverage. Found 2 minor issues (refresh token cleanup scheduling, rate limit store persistence) and 3 suggestions. Overall verdict: PASS WITH MINOR ISSUES."
---

# Review: User Authentication API

(Example artifact — abbreviated for template demonstration. A real artifact would contain the full review.)

## Review Summary
**Verdict**: PASS WITH MINOR ISSUES

| Category | Finding Count | Critical | Major | Minor | Suggestion |
|----------|--------------|----------|-------|-------|------------|
| Correctness | 0 | 0 | 0 | 0 | 0 |
| Security | 1 | 0 | 0 | 1 | 0 |
| Performance | 1 | 0 | 0 | 1 | 0 |
| Test Coverage | 1 | 0 | 0 | 0 | 1 |
| Code Quality | 2 | 0 | 0 | 0 | 2 |
| **Total** | **5** | **0** | **0** | **2** | **3** |

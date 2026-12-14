1. Bug fix
Checkout fails for about 3% of users, Safari only. Stack trace below. Don't touch the payment module. First list 3 hypotheses ranked by likelihood, then fix the top one with the smallest possible diff.


2. Refactor
Split utils.js (900 lines) into modules by responsibility. Keep every public export name unchanged. No new dependencies. Show me the file tree first and wait for my OK before writing code.


3. Code review
Review this PR like a strict staff engineer. Only flag issues that cause bugs, security holes, or failures at 10x load. Skip style nitpicks. Format: severity, line number, why it matters, suggested fix.


4. Architecture
Design a notification system for 50k users, 2 developers, $200/month budget. Compare Postgres queue vs Redis vs SQS in a table, pick one, and tell me what we'll regret about it in a year.


5. Tests
Write Vitest tests for this function. Cover empty input, unicode, and a 1M-item array. No mocks unless there's a network call. Name every test as a full sentence.
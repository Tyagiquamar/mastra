---
'@mastra/evals': patch
---

Fixed eval Vitest matchers silently passing negated assertions on invalid input: unknown scorer names, missing await, and runs without gates or thresholds now throw instead of returning a failed assertion that .not inverts. Scorer ids containing dots are now resolved by exact key before falling back to dot-paths.

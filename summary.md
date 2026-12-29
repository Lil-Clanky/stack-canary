# Stack Canary watch — error

- Selected: 0.40.26, 0.40.25
- Ran: 0.40.26, 0.40.25
- Unverified Hermes: v1.1.2, v1.1.1, v1.1.0, v1.0.8, v1.0.7, v1.0.6, v1.0.5, v1.0.4, v1.0.3, v1.0.2, v1.0.1, v1.0.0, v0.23.6, v0.23.5, v0.23.4, v0.23.3
- Failed Hermes verification: v1.1.2
- Lowest free disk (bytes): 247357804544
- Peak swap (bytes): 3291217920
- Duration (seconds): 377.38

## Regressions

- None

## Infrastructure errors

- 0.40.26: /v1/chat/completions: timeout_stall
- 0.40.26: harness_requires_launchd
- 0.40.26: harness_requires_launchd
- 0.40.25: A1 on llama3.2:3b refused: macOS memory pressure level 2
- 0.40.25: load canary-granite4-3b-h refused: macOS memory pressure level 2
- 0.40.25: load canary-qwen3.5-0.8b refused: macOS memory pressure level 2

## Isolation errors

- None

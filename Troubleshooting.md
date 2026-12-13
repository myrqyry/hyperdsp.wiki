# Troubleshooting

- Graph does not apply: check for cycles, missing/disconnected nodes, invalid parameters and unsupported plugins. Keep the previous working filter active.
- No Effect Builder dock: verify the Qt/frontend build option and correct plugin installation.
- Audio artifacts: test dry/wet, gain staging, sample rate/channel layout and CPU load. No universal deadline, zero-latency or glitch-free guarantee.
- Monitoring/Audition can enter captured desktop audio; explicitly choose an uncaptured device. Optional plugin and cross-platform behavior require separate qualification.

When reporting a problem, include version, platform, OBS/browser version if relevant, the feature used, and reproducible steps. Redact account identifiers, tokens, private file paths and signed URLs from logs.

[Report an issue](https://github.com/myrqyry/hyperdsp/issues)

---

Documented against [public source 06e4edd](https://github.com/myrqyry/hyperdsp/tree/06e4edddb89cdac550bca3cb0e78d148610b913a) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/hyperdsp/blob/main/README.md).

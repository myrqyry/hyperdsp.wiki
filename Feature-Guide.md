# Feature guide

### Shape a voice or instrument
Use coloration, dynamics, dynamic EQ/de-essing, transient, stereo and other native effects for distinct jobs. Clock Sync corrects small timestamp-derived clock discrepancies on appropriate live captures before other processing; not for ordinary local media. Native microphone profiles are procedural, not measured microphone reproductions.

### Design and apply a graph
Select the exact Graph filter in Effect Builder. Load its saved graph into a draft; add native nodes, wire inputs, edit parameters and select output. Validate before Apply. Invalid graphs retain last-good audio. Live parameters applies compatible numeric edits only when armed; structural changes require Apply. Save layouts and presets. Preview/Audition uses isolated buffers; playback needs explicit selection of an uncaptured device.

### Explore instruments and modulation
New MIDI Instrument sources start with Bass Finger; choose SoundFont or CLAP explicitly if supported. Retro Speech requires an explicit trigger and does not speak automatically. Optional Sound/Sight routes and local LADSPA/Faust/Csound plugins require compatible installed components. External native plugins/scripts execute trusted code, not sandboxed.

## Detailed references

- [README](https://github.com/myrqyry/hyperdsp/blob/06e4edddb89cdac550bca3cb0e78d148610b913a/README.md)
- [effect builder](https://github.com/myrqyry/hyperdsp/blob/06e4edddb89cdac550bca3cb0e78d148610b913a/docs/effect-builder.md)
- [effect graph](https://github.com/myrqyry/hyperdsp/blob/06e4edddb89cdac550bca3cb0e78d148610b913a/docs/effect-graph.md)
- [presets](https://github.com/myrqyry/hyperdsp/blob/06e4edddb89cdac550bca3cb0e78d148610b913a/docs/presets.md)
- [dynamic eq](https://github.com/myrqyry/hyperdsp/blob/06e4edddb89cdac550bca3cb0e78d148610b913a/docs/dynamic-eq.md)
- [clock sync](https://github.com/myrqyry/hyperdsp/blob/06e4edddb89cdac550bca3cb0e78d148610b913a/docs/clock-sync.md)
- [instrument controls](https://github.com/myrqyry/hyperdsp/blob/06e4edddb89cdac550bca3cb0e78d148610b913a/docs/instrument-controls.md)
- [ci](https://github.com/myrqyry/hyperdsp/blob/06e4edddb89cdac550bca3cb0e78d148610b913a/docs/ci.md)

---

Documented against [public source 06e4edd](https://github.com/myrqyry/hyperdsp/tree/06e4edddb89cdac550bca3cb0e78d148610b913a) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/hyperdsp/blob/main/README.md).

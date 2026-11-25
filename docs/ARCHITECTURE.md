# Proposed module interfaces

1. Score following: live audio/MIDI + piano reference score -> estimated score position (beats), timestamp (seconds), estimated tempo (BPM), confidence or uncertainty proxy if available.
2. Controller: score-following estimates + recent history + accompaniment position + score context -> target tempo, target position or phase correction, and hold/resume/recovery commands as supported by the playback engine.
3. Playback: orchestra score/MIDI + controller commands -> scheduled output and playback state feedback.

These are proposed interfaces, not verified signatures from the existing implementation. Define timestamp clock, units, missing-data behavior and supported commands before benchmarking. Treat silence and low confidence explicitly.

# REVIEW — BU-209 Week 4 explainer

## Creative calls

- The person answered "everything", so the three storylines were merged into one film:
  the Campus Connect world (notice board, chat, platform, stakeholders), the single
  `PRD.md` object followed from a client sentence to the team branch, and the hard
  zero-stakes beats (AI = 0, PDF/DOCX = 0, one copy = 0).
- The lecture's 20 slides are compressed to the six discovery steps plus the assignment
  rules; every on-screen fact and number traces to the PPTX or the brief.
- Local voice (macOS `say`, Samantha, 165 wpm) was used because Kokoro could not install
  offline and HeyGen was not signed in. There is no music bed: no catalog or local music
  model was available. The delivery is narration-only by design.

## Storylines not built

None — the recommendation, the bold "Zero Stamp" opening and the campus walkthrough were
all folded into this one cut, as requested.

## What was measured, what was only inspected

- Measured: `check` is clean — 0 errors, 0 warnings across lint, runtime, layout, motion,
  contrast, craft and audio. Every scene cut was pixel-scanned: no frame at a cut is
  uniform ground, and incoming titles are measurably sliding.
- Inspected by code/pixel analysis, not by human eye: this model cannot view images, so
  the visual pass used the CLI audits plus an independent sub-agent's raw-RGB scans of the
  review sheets. The rendered audio will be measured with `hyperframes audio --json`
  (present, hits, loudness), not heard.

## Weakest shot

Scene 13, the PRD anatomy sheet. Eleven headings in two columns is the densest frame in
the film. With more time I would split it into two beats — context sections, then build
contract — or animate a single page whose sections stack down the page.

## Warnings kept on purpose

None. The final check reports zero warnings.

## Known environment notes

- HyperFrames CLI 0.9.69 is pinned; 0.9.70 is available.
- `npx hyperframes` hung on this machine, so the cached 0.9.69 binary was invoked directly.
- Kokoro TTS (`kokoro-onnx`, `soundfile`) could not be installed offline; macOS `say`
  supplied the narration.

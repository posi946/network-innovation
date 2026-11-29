# BU-209 Week 4 — Product Discovery & the PRD

A narrated, 2-minute explainer built with HyperFrames from
`BU-209 Week 4 Stakeholder Meeting and PRD power points (Campus Connect).pptx`
(20 slides + speaker notes) and the Week 4 assignment brief.

It explains three things at once:

1. **The context** — why Week 4 has no code: a client's one-line request is not a
   specification, and Campus Connect is the worked example.
2. **The method** — the five discovery questions, stakeholder interviews, confirmed vs
   open questions, goals → needs → requirements, user stories, acceptance criteria,
   functional vs non-functional requirements, MoSCoW, and the MVP.
3. **The assignment** — an extensive PRD on a real problem, built on deep research before
   choosing a language; AI-generated work = 0; the file must be `PRD.md` in Markdown
   (Word/PDF = 0); work in the team's branch; one person pushes one copy; the instructor
   marks on GitHub.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | Root composition: 16 scene hosts + 16 narration clips, `data-duration="141.93"` |
| `compositions/s01.html`–`s16.html` | One scene each: layout, CSS, GSAP timeline |
| `assets/audio/vo01.wav`–`vo16.wav` | Narration, one clip per scene |
| `assets/audio/vo_meta.json` | Narration text, word count, measured duration |
| `SPEC.md` | Director's brief: palette, type, motion roles, shot list, banned looks |
| `STORYLINES.md` | The three candidate storylines; the one built merges all three |
| `REVIEW.md` | Delivery note: creative calls, what was measured vs inspected, weakest shot |
| `TIMELINE.json` | Scene starts, durations and narration lengths |

## Run it

```bash
npm run dev      # Studio preview at http://localhost:3002
npm run check    # lint + runtime + layout + motion + contrast + craft + audio
npm run render   # renders/<name>.mp4
```

## Sound

Narration is a local macOS `say` voice (Samantha, 165 wpm), converted to mono 44.1 kHz
WAV with FFmpeg. There is **no music bed**: no catalog or local music model was available
offline. The film is narration-only by design.

## Scene map

| # | Beat |
| --- | --- |
| 1 | A client sentence types into an empty brief; "is that enough to start coding? No." |
| 2 | Before code, ask five questions |
| 3 | Campus notice board and chat threads — no central marketplace |
| 4 | Campus Connect links buyers and sellers; one student can be both |
| 5 | Who has a stake: founder, sellers, buyers, administrators, support/finance |
| 6 | Interview to uncover requirements, not assumptions |
| 7 | Confirmed decisions vs open questions |
| 8 | Business goal / user need translated into a system requirement |
| 9 | A user story plus acceptance criteria that make "done" testable |
| 10 | Functional vs non-functional requirements, with numbers |
| 11 | MoSCoW prioritisation and the firm "won't have" boundary |
| 12 | The MVP is deliberately limited, not unfinished |
| 13 | The PRD's eleven sections on one shared page |
| 14 | The grading rules: AI = 0, PDF/DOCX = 0, one copy = 0 |
| 15 | `PRD.md` in the team's branch; one push, one copy; marks on GitHub |
| 16 | Close: understand the problem before writing the solution |

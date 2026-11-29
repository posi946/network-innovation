# SPEC — BU-209 Week 4 explainer

**Picked storyline:** "Everything" — one film combining all three: the Campus Connect
world from *Across the Campus*, the single `PRD.md` file journey from *The File That Gets
Graded*, and the hard zero-stakes beats from *The Zero Stamp*. See `STORYLINES.md`.

GOAL: The viewer leaves knowing that Week 4 is research and a PRD.md submission, not code —
and can name the six discovery steps and the three strict format/submission rules.

OUTPUT: HyperFrames, 1920 × 1080, 30 fps, 16:9.

TIME: root `data-duration` = measured voice timeline (target 128 s = 3840 frames);
scene duration = length of its TTS line + 0.6 s hold, measured from the WAV; no BPM
(no music bed available without HeyGen sign-in).

LOOK:
- ground: warm desk #F4F1EA, flat, 2% fibre grain on the desk only;
- ink: near-black #1A1A1A; secondary grey #6B6459;
- accent: assignment red #C0392B, used only on a zero stamp, the open-question mark
  and the final single-copy push; one accent focus per shot;
- display: Archivo Black 78 px, -0.02em tracking; body: Inter 34 px, -0.01em;
  mono for filenames only: IBM Plex Mono 40 px;
- medium: paper and ink on a desk — flat sheets with a 0.12 opacity / 8 px blur contact
  shadow, no gradients, no glass;
- light: single key from upper left, no vignette, no glow; depth only via the contact shadow.

OBJECTS: a client sentence (editable text), a WhatsApp-style chat sheet, a campus notice
board, an interview notepad with two columns (CONFIRMED / OPEN), a user-story card
("As a … I want … so that …"), a requirements table (FR-01…09), a MoSCoW grid, an MVP
checklist, a `PRD.md` file, a red `0` stamp, a GitHub branch with one file.

MOTION: eases by role — enter `power3.out` over 9 frames, move `power2.inOut` over 14
frames, exit `power2.in` over 7 frames, camera push `power2.out` over 30 frames;
stagger between list items 4 frames; one hero move per shot; stamp hits are `tl.set`
(0 ms) with a 3-frame recoil; no breathing loops on type.

SHOTS (frame ranges are targets; final ranges follow measured TTS durations):
1. 0–~9  | a one-line client request types into a blank editor; cursor blinks; hero = the sentence.
2. ~9–~18 | the sentence splits into five questions ("what, who, what does, rules, first version").
3. ~18–~27 | campus notice board + chat threads converge into one missing centre ("no central marketplace").
4. ~27–~36 | Campus Connect diagram grows: students → platform → students; note "one user, both roles".
5. ~36–~45 | five stakeholder names arrive around the platform; each gets a one-line interest.
6. ~45–~54 | interview sheet: four question groups appear one by one; last line "not assumptions".
7. ~54–~63 | notepad splits CONFIRMED / OPEN; open questions get red marks.
8. ~63–~72 | two columns, business goals vs user needs; a need slides across and becomes "system shall …".
9. ~72–~81 | a story card fills in as narrated; acceptance ticks land one at a time.
10. ~81–~90 | requirements table fills FR-01…09; then two cards: WHAT / HOW WELL with numbers.
11. ~90–~99 | MoSCoW grid fills four buckets; W bucket gets a firm boundary line.
12. ~99–~108 | MVP checklist ticks six items; "not unfinished" printed beneath.
13. ~108–~117 | PRD sheet assembles eleven section headings in order; last row is open questions.
14. ~117–~126 | three red zero stamps hit in sequence: AI, DOCX/PDF, more than one copy.
15. ~126–~135 | `PRD.md` lands in a team branch; single push; the final line holds 2 s.
16. ~135–~142 | close: "Understand the problem before writing the solution."

BANNED: dark void, glow/particles, purple/blue gradients, glass cards, cream-paper serif,
numbered "01 / 02" labels, mono caps decoration, everything centred, everything fading and
sliding up at once, three cards in a row, a docked logo, a bullet slide, a narrator reading
the on-screen sentence word for word, titles that drift after landing.

QA: snapshot at 2 s (typed sentence), 12 s (five questions), 24 s (notice board),
32 s (platform diagram), 50 s (interview groups), 59 s (confirmed/open), 68 s
(translation), 77 s (acceptance ticks), 85 s (requirements), 95 s (MoSCoW),
104 s (MVP), 113 s (PRD sheet), 122 s (zero stamps), 132 s (branch), 139 s (close).
Check the audio mix has narration present and no clipping; there is no music bed.

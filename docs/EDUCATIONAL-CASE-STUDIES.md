# Educational design case studies

These are design case studies, not measured impact evaluations. Classroom examples are illustrative.

## EduBoard — reducing fragmented administration
[Repository](https://github.com/purysho/EduBoard)

**Problem:** Teachers often manage attendance, assessment, lesson planning and family communication in separate systems. Re-entering information can consume preparation time.

**Design response:** A unified teacher workspace with local-first records and a separate family-facing portal. The teacher remains responsible for assessment and communication.

**Illustrative workflow:** Record attendance, review rubric evidence, prepare a report and share only the appropriate family-facing information.

**Engineering considerations:** Data boundaries, backup and restoration, access control, offline behaviour and deployment configuration. Local-first does not by itself guarantee confidentiality.

**Evaluation plan:** Compare time and errors for representative administrative tasks; test backup restoration and family access boundaries using fictional records. No measured time savings are claimed.

## Orbit — structured speaking opportunities
[Repository](https://github.com/purysho/Orbit)

**Problem:** Repeated partner combinations can limit the variety of classroom conversations; manually organising rotations consumes lesson time.

**Design response:** Generate timed rounds with partner rotations, explicit speaking roles, attendance and pairing restrictions. Teachers preview and adjust the schedule.

**Illustrative workflow:** A class of 40 completes four 90-second rounds, with alternating speaking roles and a projected prompt.

**Engineering considerations:** Seeded scheduling, constraint validation, odd attendance handling, preserving completed rounds and projector readability.

**Evaluation plan:** Record distinct partners, repeated pairings, transition time and observed speaking opportunities. Participation is not a proxy for proficiency; no improvement in attainment is claimed.

## Redact — progressive retrieval practice
[Repository](https://github.com/purysho/Redact)

**Problem:** Recognising visible text is different from recalling it independently.

**Design response:** Gradually remove selected information from teaching materials and invite learners to reconstruct it, with teacher-controlled difficulty.

**Illustrative workflow:** Present a target sentence, progressively remove words, ask learners to reconstruct it, then reveal the original for feedback.

**Engineering considerations:** Preserve source text, support predictable reveal stages, readable projection and local material handling.

**Evaluation plan:** Compare delayed independent recall using equivalent tasks, record errors and avoid interpreting immediate recognition as durable learning. No measured learning gain is claimed.

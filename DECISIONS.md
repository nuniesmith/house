# Decisions and open questions

This is the shared record for Jordan, Kayla and their agents: what has been decided about the house, and what is still open.

The full requirements are in [`docs/house/Program-Review-2026-12-14.md`](docs/house/Program-Review-2026-12-14.md). Its section numbers (C1, D3, §10 and so on) are referenced below.

**How to use this file**

- **Add** an entry whenever Jordan or Kayla decides something about the house. Each entry gives:
  - the date;
  - the decision;
  - who decided it;
  - where it came from.

  An agent adds an entry only when one of them states the decision. It records who said it.
- **Never** edit or delete an old entry. If a decision changes, add a new one that says what it supersedes.
- When an open question is answered, tick it, then add the decision to the log.
- **This repository is public.** Entries hold design decisions only, so leave out:
  - budget figures;
  - anything about anyone's health, body, age or family plans;
  - personal remarks.

  See `AGENTS.md` §3.

## Open questions

- [ ] **Q1.** Basement ceiling: 9 ft or 10 ft? *Who:* Jordan and Kayla. *See:* Program review C1.
- [ ] **Q2.** Pool: fully or partly recessed, and what size (15 × 15, 10 × 20 or 12 × 24 ft)? Needed before the foundation design. *Who:* Jordan and Kayla. *See:* C2.
- [ ] **Q3.** Theatre: mandatory or high priority? Tiers cast in the slab, or built up on top? *Who:* Jordan and Kayla. *See:* C3.
- [ ] **Q4.** A separate dining room, or a dining zone for 8 that stretches to 20 or more? *Who:* Jordan and Kayla. *See:* C4.
- [ ] **Q5.** Music room priority. *Who:* Jordan and Kayla. *See:* C5.
- [ ] **Q6.** Gym priority, and whether it gets a basement room. *Who:* Jordan and Kayla. *See:* C6.
- [ ] **Q7.** How many pickup-length garage bays: 1 or 3? *Who:* Jordan and Kayla. *See:* C7.
- [ ] **Q8.** Is the outdoor kitchen/BBQ screened or open? Drop the screened porch as a hot tub spot? *Who:* Jordan and Kayla. *See:* C8.
- [ ] **Q9.** Radiant floors and snowmelt: confirm which areas (the questionnaire answer starts "No hydronic"). *Who:* Jordan. *See:* C9.
- [ ] **Q10.** Kitchen ventilation (Step 11B): cooking fuel, hood type, cooktop wall, and which use gets the one exterior wall. *Who:* Kayla and Jordan. *See:* §7.6.
- [ ] **Q11.** The access order before the basement is used: stair lift, elevator timing, accessible route, interim main-floor shelter (Q74–Q77). *Who:* Jordan and Kayla. *See:* §8.
- [ ] **Q12.** Exterior basement entrance: keep or drop (cost, snow, moisture). *Who:* Jordan and Kayla. *See:* D4.
- [ ] **Q13.** Option H as the layout base: Kayla's sign-off. *Who:* Kayla. *See:* §1.
- [ ] **Q14.** Add Jordan's answers that are missing from the room register to House Study v3 (fireplace, pool and games tables, bar equipment, central vacuum, snowmelt, garage items). *Who:* Kayla (workbook). *See:* §4.
- [ ] **Q15.** Will there be an upper floor? The questionnaire says optional spaces only. *Who:* Jordan and Kayla. *See:* §5.3.
- [ ] **Q16.** Engineer review: basement wall height (CS-01), pool shell and recess, elevator pit, garage attic storage. *Who:* Engineer. *See:* §12.

## Decision log

Newest first.

### 2026-12-14

- **The floor plan is drawn in Plan7Architect Ultimate, outside the repo.** The SCAD models are rebuilt, and the house images regenerated, only once the final plan is in. *Jordan.*
- **Old images removed.** Renders of superseded layouts and the old drawing set (PDF and DXF) were removed from the repo. They stay in git history at `ab36edc`. *Jordan.*
- **Option H is the base** for applying the program. Kayla's sign-off is not recorded yet (Q13). *Jordan.*
- **Program decisions D1–D14**, in program review §2, cover:
  - the master tub at move-in;
  - a basement pool and hot tub, with structural provisions built now;
  - a conditional exterior basement entrance;
  - the elevator reserved now and installed later;
  - the whiskey lounge separate from the theatre and gaming;
  - the library preference;
  - a three-bay garage with indoor washing;
  - a detached in-law suite later;
  - the shop as a separate project;
  - the mechanical and network rooms;
  - 9 ft ceilings as the baseline;
  - no greywater reuse;
  - the costing approach.

  *Jordan (questionnaire) and Kayla (planning sessions, with Jordan's input).*
- **Construction timing**, in program review §8: Q1–Q85, with Q78–Q85 at the recommended ranks. *Kayla, with Jordan's input.*

### 2026-11-17

- Kayla's four Remplanner plan sets were reviewed. None is buildable as drawn (124 findings); V1-2 ranked first as a base to edit. The report is on branch `fable-kayla-plans-review-2026-11`. *Review only, no decision.*

### 2026-11-11 (round 3, PR #23)

- **Shape: a central hub.** Keep the main floor near 3,500 sq ft. *Jordan and Kayla.*
- **The library stays on the main floor.** *Kayla.* (Later relaxed: see D7 on 2026-12-14.)
- **Elevator: reserve the space, install it later; the stair stays.** *Jordan.*
- **Option H recommended** (3,571 sq ft heated main floor; library 15 × 16 ft; no daily route through the living room). Option G was stopped: the suite didn't fit its arm.

### 2026-11-10 (round 2, PR #22)

- Options D, E and F (main floor under about 3,000 sq ft) were not liked. Too much walking through the living rooms, and too linear. *Kayla.*

### 2026-11-09 (round 1, PRs #20 and #21)

- Options A, B and C were too big, and C's deep rectangle would leave the middle dark. *Jordan.*
- Aim for a smaller main floor, with more rooms in the basement and space for a future elevator. *Jordan and Kayla.*

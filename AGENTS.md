# AGENTS.md — house

Shared context for **Jordan, Kayla and any AI agent** working in this repo: Claude Code, Codex, Cursor, or ChatGPT through its GitHub connector. Read all of it before changing anything.

When the state of the project changes, update §2 in the same change, so the next person or agent starts from the truth.

**For Jordan and Kayla:**

- Start every agent session by pointing it at this file. Claude Code, Codex and Cursor pick it up by themselves. With ChatGPT, say: "Read AGENTS.md, DECISIONS.md and docs/house/Program-Review-2026-12-14.md in nuniesmith/house first."
- When you decide something, have the agent add it to [`DECISIONS.md`](DECISIONS.md).

## 1. What this repo is

- **The build:** a house in Alberta. It covers:
  - the main house;
  - Jordan's parents' house (reference images in `docs/small_house/`);
  - Jordan's shop (`docs/shop/`, `models/shop.scad`);
  - the site (`models/site.scad`).
- **The models:** OpenSCAD, in **feet**. They are for visualisation and planning only. **Not construction documents, not engineered.**
- **Who decides:** Jordan and Kayla. Agents gather evidence, draft, check and model. **Jordan and Kayla make the choices.**

## 2. Standing state (2026-12-20). Read before modelling anything

**The floor plan**

- **It is being drawn in Plan7Architect Ultimate, outside the repo.**
- Until the final plan is in the repo (§6):
  - **don't rebuild the house models;**
  - **don't regenerate house images.**
- The models in `models/` still show the **November 2026 layout**, which the program has superseded. Don't present them as current.
- If a task assumes a layout decision that hasn't been made, stop and say so. Don't build on a guess.

**The program**

- [`docs/house/Program-Review-2026-12-14.md`](docs/house/Program-Review-2026-12-14.md) is the **current program**. It draws on:
  - Jordan's questionnaire;
  - Kayla's planning sessions;
  - checkpoint 03;
  - House Study v3.
- It replaces the requirements in `docs/house/Redesign-and-Spec-2026-11-02.md`. That spec stays as the record of how the November model was built.

**Decisions and open questions**

- They are in [`DECISIONS.md`](DECISIONS.md).
- Check the open questions before you assume anything they cover: basement height, pool recess, dining room, theatre, garage depth and so on.

**The layout base**

- On 2026-12-14 Jordan chose **Option H** (round 3, the knuckle hub) as the base for applying the program. **Kayla's sign-off is not recorded.**
- The Plan7Architect plan becomes the layout of record once it is final.

**Images**

- Renders of superseded layouts, and the old drawing set, were removed on 2026-12-14.
- They are in git history at commit `ab36edc`. The README shows how to restore one.

**Kayla's planning interview**

- [Step 11 decisions](docs/house/Step-11-2026-12-16.md) and [Steps 12–13](docs/house/Step-12-13-2026-12-20.md) update the program. Resume at **13D, D23–36** (outdoor sightlines and screened porch). 11G is paused for Jordan, including G158–174. His IT inventory, music and theatre levels, and shop distance are pending too.
- The planning workbook, checkpoints and chat logs stay **outside** this repo, because they hold private details (§3).

**History**

- Layout options rounds 1–3 (A–H) are in `docs/layout-options/`.
- The November multi-agent review is in `docs/review-agents/`.
- Kayla's four Remplanner plan sets were reviewed on branch `fable-kayla-plans-review-2026-11`. None is buildable as drawn; V1-2 ranked first as a base to edit.

## 3. Privacy: this repository is PUBLIC

Everything committed can be read by anyone, and stays in git history even after it is deleted.

**Never put any of these in files, commit messages or pull requests:**

- Budget figures, prices the household would pay, income, or any other household financial data. Published construction-cost research is fine.
- Anything about anyone's health, medical conditions, mobility, body, age or family plans.
- Personal remarks, jokes or quotes from planning chats.
- The raw planning files:
  - ChatGPT conversations or share links;
  - the questionnaire;
  - House Study workbooks;
  - checkpoints;
  - archives;
  - photos of people or of the inside of a home.
- The site address, the legal land description, or anyone's contact details. Plan7Architect title blocks often carry these: clean them before committing an export.

**How to write about private sources**

- Write accessibility needs in generic terms only: "elevator reserve", "stair-lift-ready stair", "curbless shower", "reachable controls".
- Never give a lift's weight rating.
- When you summarise a private source, keep only the design requirement, and cite it by ID (for example "JQ-F2" or "HS3 #24"). The IDs are explained at the top of the program review.

If you find private data already committed, stop and tell Jordan and Kayla. Don't try to rewrite git history yourself.

## 4. Decisions

- Layout, rooms, sizes and priorities belong to Jordan and Kayla.
  - Present options with evidence; don't choose for them.
  - Don't merge an option into `models/` without their decision.
- Record every decision in `DECISIONS.md`: the date, the decision, who decided, and the source.
  - Never edit or delete an old entry. Add a new one that supersedes it.
- If a choice needs one of them and they haven't answered, ask. If you can't ask, add it to the open questions instead of guessing.
- Some items are for a licensed Alberta engineer or the relevant trade: structure, foundations, the pool shell, gas and electrical. Mark them as review items. Never claim engineering approval.

## 5. Evidence

- Every finding, and every pro or con, needs evidence. That means one of:
  - a number measured from the model or plan;
  - a `file:line`;
  - a render;
  - a code citation (document and page).
- No adjectives without numbers behind them.
- **Codes in the library** (`docs/codes/`):
  - the National Building Code – 2023 Alberta Edition;
  - NECB 2020;
  - the National Plumbing Code 2020;
  - the Alberta Private Sewage Systems Standard of Practice 2021;
  - the Alberta Electrical Utility Code 2022.
- **Codes not in the library:** the Canadian Electrical Code and CSA B149.1 (gas). Mark those items "needs CEC check" or "needs B149 check". Never cite them from memory.

## 6. The workflow from here

1. **Finish the questions.** Resume at the point in §2 and check the open questions in `DECISIONS.md`.
2. **Finish the floor plan** in Plan7Architect.
3. **Bring the plan into the repo.**
   - Export each level, and the site plan if drawn, as PDF. Add DXF or DWG too, if your edition exports it.
   - Put the exports in `docs/house/plan7/`, named `YYYY-MM-DD-<level>.<ext>`.
   - Clean the title blocks first (§3).
   - Commit the native Plan7Architect project file only if Jordan and Kayla both agree. It may carry the address.
4. **Check the plan** against §10 of the program review. Record each failure as a decision or an open question.
5. **Rebuild the SCAD from the plan.** Trace from the DXF where there is one.
   1. `models/house_lib.scad`: floor-to-floor height and the stair.
   2. `models/main_floor.scad`, `models/basement.scad` and `models/foundation.scad`.
   3. The sections in `models/house_combined.scad`, then `models/site.scad` and `models/export.scad`.
   4. Run the checker: `python3 tools/check_layout.py models/main_floor.scad models/basement.scad`.
6. **Regenerate the images.**
   1. The renders: commands in `README.md`. Render `docs/house/house_front.png` and `docs/house/house_back.png` first.
   2. The drawing set: `python3 tools/make_drawings.py`.
7. **Update** `README.md`, §2 of this file, and `DECISIONS.md`.

## 7. Repo map

| Path | What |
|---|---|
| `README.md` | Overview, file table, render commands |
| `DECISIONS.md` | Decision log and open questions |
| `docs/house/Program-Review-2026-12-14.md` | The current program, with the checks for the next plan |
| `docs/house/` | Earlier house reviews and the November spec |
| `docs/layout-options/` | Options rounds 1–3 (A–H): briefs, decision packs, review panels, each option's SCAD |
| `docs/review-agents/` | The November multi-agent review, Kayla's notes and checklist |
| `docs/permit/` | Engineering brief and permit roadmap (text). The drawing set is regenerated later |
| `docs/shop/` | Jordan's shop plan |
| `docs/small_house/` | Reference images for Jordan's parents' house |
| `docs/codes/` | The code PDFs (§5) |
| `models/` | OpenSCAD models (November 2026 layout) |
| `tools/` | Layout checker, model data export, drawing set |

## 8. Modelling conventions

**Frame:** x points east, y points north (y = 0 is the front wall), and z = 0 is the main floor.

**Row formats**

| Item | Format |
|---|---|
| Room | `[label, x0, y0, x1, y1, ceiling, kind, z0, tag, label_at]` |
| Door | `[x, y, axis, width, type, swing, tag]` |
| Window | `[x, y, axis, width, sill, height]` |

**Shared library:** `models/house_lib.scad` holds the floor-to-floor height and the stair. Every level `use`s it, and so does `models/shop.scad`.

**Tools:** you need `openscad` (run it headless with `xvfb-run -a openscad …`) and Python 3 with matplotlib, shapely and ezdxf. On Debian or Ubuntu, `.agents/setup` installs them all (Amp orbs run it automatically); it has been checked with OpenSCAD 2021.01.

**Checks after a model change** (GitHub runs the first two on every pull request that touches `models/` or `tools/`)

- `python3 tools/check_layout.py`: the layout checker, about 2 s. It exits non-zero on any problem.
- `python3 tools/model_data.py > /dev/null`: fails if `models/export.scad` warns.
- `python3 tools/make_drawings.py` takes about 3 minutes and **writes tracked files in `docs/permit/`**. Until §6 step 6, run it only in a scratch copy of the repo, so no superseded drawings get committed.

## 9. Git

- Work on a branch, and open a pull request into `main`. Jordan merges.
- Never force-push or rewrite history.
- Keep one topic per pull request.
  - Say what changed for Jordan and Kayla.
  - Give its status: ready to merge, or not, and why.
- Commit messages and pull requests follow §3.
- If you can read Jordan's agents repo, its `soul.md` and `memory.md` add general working rules. For the house, this file is the source of truth.

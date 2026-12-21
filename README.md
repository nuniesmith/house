# house

OpenSCAD models of the house, the shop and the site. Units are feet;
visualisation only, not construction documents.

**Start with [`AGENTS.md`](AGENTS.md).** It is the shared brief for Jordan,
Kayla and any agent: the current state, the privacy rules (this repository
is public) and the workflow.

Where things stand (2026-12-20):

- The floor plan is being drawn in **Plan7Architect**, outside the repo.
  The models and images will be rebuilt from it once it is final.
- The requirements are in
  [`docs/house/Program-Review-2026-12-14.md`](docs/house/Program-Review-2026-12-14.md).
  Read [Step 11 through H90](docs/house/Step-11-2026-12-16.md) and the
  [updates through Step 13](docs/house/Steps-11-13-2026-12-20.md) alongside it.
  The decisions and open questions are in [`DECISIONS.md`](DECISIONS.md).
- The models in `models/` still show the **November 2026 layout**, which is
  now superseded. [`docs/house/Redesign-and-Spec-2026-11-02.md`](docs/house/Redesign-and-Spec-2026-11-02.md)
  describes how that model was built. It covers:
  - the stair;
  - the foundation;
  - the pool and hot tub concrete;
  - the tiered theater floor;
  - the basement exit stair.

**Engineering and permits:** [`docs/permit/`](docs/permit/README.md) holds:

- the engineering brief;
- the Alberta permit roadmap and checklist;
- the door, window and room schedules.

All of these were written for the November layout. Its drawing set and DXF
plans were removed with the old images. `tools/make_drawings.py` regenerates
them once the model follows the new plan.

Its §1 still applies to any plan: the 600 m² building-area limit for Part 9
of the building code.

| File | What |
|---|---|
| `models/main_floor.scad` | Main level of the November 2026 layout: rooms, doors, windows, kitchen and bath fixtures, furniture, porches, hipped roof, the floor framing |
| `models/basement.scad` | Lower level of the November 2026 layout, with 12 ft ceilings: music room, gym, theater, pool + spa + pool bath, pet room, living room, utility, laundry, the exit stair up to the back yard, and windows in two light wells |
| `models/foundation.scad` | The concrete: ICF basement walls and footings, slab, theater tiers, pool + spa shells, the exit stair's areaway, frost walls, garage slab, porch piers, and the earth for sections |
| `models/house_combined.scad` | Everything together (it `use`s the files above): assembled, exploded, foundation and section views |
| `models/house_lib.scad` | Shared modules, the floor-to-floor height and the stair |
| `models/shop.scad` | The 100 × 100 ft 4-bay shop (behind the house, Bay 1 utilities southernmost) with pull-through doors on the two truck bays and the wash bay (3 bays, 6 doors), the pit, the wash-bay drain and the Bay 1 utility rooms |
| `models/site.scad` | The property. `phase = "house"` (the default) shows the house first, with what it needs: the driveway from the road on the south, the power / gas / fibre corridor, a propane tank option, Starlink, the septic tank, field and reserve area on the west side by the basement utility room, and the well on the east side. The future shop's spot is dashed. `phase = "full"` adds the shop, its wrap-round drive and tree belt, and the buried service lines from the house. There is no tunnel any more |
| `models/export.scad` | Echoes every table of the model, one per line, for the tools |
| `tools/check_layout.py` | Layout checker (needs `openscad` on `PATH`) |
| `tools/model_data.py` | Reads the model's tables through `models/export.scad` |
| `tools/make_drawings.py` | Writes the drawing set, DXF plans and schedules into `docs/permit/` (needs `openscad`, matplotlib, shapely, ezdxf) |

Research and planning documents live in `docs/`:

- `docs/house/` has the program review, the earlier reviews and the
  November spec.
- `docs/house/House-Review-and-Research-2026-10-28.md` is the earlier house
  review and build research for Alberta.
- `docs/layout-options/` has layout options rounds 1–3 (A–H), with their
  decision packs and review panels.
- `docs/review-agents/` has the November multi-agent review, plus Kayla's
  notes and checklist.
- `docs/permit/` has the engineering brief and the permit roadmap.
- `docs/shop/` has Jordan's shop base plan, with renders of the shop model.
  The shop is a later, separate project. Its utility-hub and tunnel ideas
  are superseded (see its Nov 3 note).

## Images

On 2026-12-14 the renders of superseded layouts were removed. That covers:

- the November model's plans, sections and 3D views, and the plan scans
  they were traced from;
- the renders of layout options A–H;
- the old drawing set (PDF and DXF);
- the site renders and the shop's tunnel-era diagrams.

New images come from the model once it follows the Plan7Architect plan
(`AGENTS.md` §6).

Every removed file is still in git history. To restore one, for example
Option H's plan:

```bash
git checkout ab36edc -- docs/layout-options/round-3/option-h-knuckle-hub/plan_h.png
```

You can also re-render any of them from its SCAD file, which is still in the
repo (see the commands below).

## Options

Set them in the OpenSCAD Customizer or with `-D name=value`.

`house_combined.scad`:

- **`mode`**:
  - `assembled`: the house on its lot.
  - `exploded`: the main floor lifted off the basement; `explode_gap` sets
    the distance.
  - `basement_only`, `main_only`.
  - `foundation`: the concrete alone.
  - `section`: a vertical cut through everything, earth included.
- **`section`** (with `mode="section"`):
  - `A`: east-west through the stair, theater and pool.
  - `B`: along the stair.
  - `C`: through the theater.
  - `D`: through the pool and spa.
  - `E`: along the basement exit stair.
  - `custom`: set `cut_axis` (`x`/`y`) and `cut_at` yourself.

  Cut faces are drawn darker than the surfaces beyond them.
- **`show_roof`, `roof_opacity`, `roof_color`**: the roof (blue by
  default). Section views leave the roof out unless `section_roof=true`.
- **`show_furniture`**, and **`show_ground`** (the lawn in the assembled
  view).

`site.scad`:

- **`phase`**: `house` (the house and its services, built first) or
  `full` (with the future shop).

`foundation.scad`:

- **`part`**: `all`, `basement` or `frost`.
- **`show_earth`**: draw the earth around it.

## Editing

Each floor is a set of tables at the top of its file. In
`models/main_floor.scad`:

- `main_rooms()`: `[label, x0, y0, x1, y1, ceiling, kind, ...]`
- `main_doors()`: `[x, y, axis, width, type, swing, ...]`
- `main_windows()`, `main_fixtures()`, `main_furniture()`

The coordinates:

- Both floors use the same frame, in feet. x runs east and y north; x = 0
  is the garage's west wall and y = 0 the front wall of the den and the
  breakfast bay.
- z = 0 is the main floor. The basement floor is `floor_to_floor()`
  (13.75 ft, for 12 ft ceilings) below it.
- Every table format is described at the top of `models/house_lib.scad`.

After editing, run the checker:

```bash
python3 tools/check_layout.py
```

It checks:

- every door joins the rooms it should;
- every leaf swings clear of walls, fixtures and other leaves;
- every room is reachable;
- rooms neither overlap nor leave slivers between them.

Rendering from the command line (from `models/`), e.g. the main-floor plan
and section A:

```bash
openscad -o plan.png --imgsize=3600,2300 --projection=o \
  --camera=69,25.7,0,0,0,0,235 -D show_roof=false main_floor.scad
openscad -o section_a.png --imgsize=3000,1000 --projection=o \
  --camera=69,40,-4,90,0,0,190 -D 'mode="section"' -D 'section="A"' house_combined.scad
```

`tools/make_drawings.py` puts two renders on its cover sheet:

- `docs/house/house_front.png`, a three-quarter front view of
  `house_combined.scad` with `mode="assembled"`, about 2000 px wide;
- `docs/house/house_back.png`, the back view.

Render both first. If either is missing, the cover leaves its space blank.

For sections B–D, look east with `--camera=<x>,25,-4,90,0,270,150`;
for E, look north with `--camera=57,65.75,-7,90,0,0,70`.
Sections take a minute or two each: every cut face is computed exactly.

The drawing set is regenerated, after any change to the model, with:

```bash
python3 tools/make_drawings.py
```

It renders the elevations, sections, roof and site views with OpenSCAD
and caches them in `build/` (ignored by git) until a model file changes.
Then it draws every sheet from the model's tables.

# House program review: 14 December 2026

**Status.** The requirements are now well defined. The floor plan is not.

- The floor plan is being drawn outside this repo in **Plan7Architect Ultimate**.
- The models in `models/` and the November documents still show the November 2026 layout. This program supersedes it.
- Nothing here is a construction document or an engineering opinion.

This review compares the household's planning sources and turns them into one program for the next floor plan:

- where the sources agree (§2);
- where they disagree (§3);
- what Jordan asked for that the register is missing (§4);
- the program space by space (§5–§9);
- checks to run on the Plan7Architect plan (§10);
- what the models must change (§11);
- items for the engineer (§12).

| Key | Source | In this repo? |
|---|---|---|
| **JQ** | Jordan's home questionnaire: 186 written answers, IDs A1–H17 | No (private) |
| **KC** | Kayla's planning sessions (ChatGPT): the archived interview (Steps 1–11A) and the 14 Dec answers. IDs: R1–R22 reconciliation, KM-A1–KM-E7 mechanical and plumbing, P1–P4 cost approach, Q1–Q85 phasing | No |
| **CP3** | House planning checkpoint 03, 14 Dec 2026 | No |
| **HS3** | House Study v3 workbook: 17 sheets; room IDs #1–#61 | No |
| PS, PC, LS | Basement pool study, pool comparison, room light study (archive PDFs) | No |
| V-A1…, V-B1… | Ventilation items in CP3 and HS3 (Step 11A and 11B) | No |

> **Privacy.** This repository is **public**. The sources hold private household details. This review records design requirements only. It leaves out:
>
> - budget figures;
> - anything about anyone's health, body, age or family plans;
> - personal remarks.
>
> Accessibility appears in generic terms only: elevator reserve, stair-lift-ready stair, curbless shower, reachable controls.

The latest decisions win over older studies (CP3: "The latest decisions take precedence over the older studies in the archive").

---

## 1. Where things stand

**Floor plan**

- It is being drawn in Plan7Architect outside the repo.
- When it is final, its plans come into the repo. The SCAD models are then rebuilt from them, and the renders and drawing set regenerated. `AGENTS.md` has the workflow.

**Layout base**

- On 14 Dec 2026, Jordan chose Option H (round 3, the knuckle hub) as the base for applying this program.
- Kayla's sign-off is not recorded.
- H's numbers and its review panel are in [`docs/layout-options/round-3/`](../layout-options/round-3/DECISION-PACK.md).

**Images**

- Every render of a superseded layout was removed on 14 Dec 2026.
- They are kept in git history at commit `ab36edc`. The README says how to restore any of them.

**Kayla's interview**

- Steps 1–10 are complete for preliminary planning.
- Step 11A (whole-house ventilation) is complete, with provisional recommendations.
- [Step 11](Step-11-2026-12-16.md) and [Step 12–13](Step-12-13-2026-12-20.md) decisions supersede conflicting requirements below. Resume at 13D. Aquatic decisions await Jordan.

**Room register**

- It has 61 entries (HS3 Rooms).
- HS3 says a room count or total area can't be read from it. The floor plan sets those.

## 2. Decisions that change the plan

Taken from CP3's "Decisions that change the plan" and checked against JQ and KC.

| # | Decision | Sources |
|---|---|---|
| D1 | The master bathroom is finished at move-in, tub included. The pool, hot tub and sauna come later | JQ-G15; CP3 Q8 |
| D2 | A basement pool is the primary scenario. Alternatives stay for cost comparison only. Pool and hot tub go together, indoors, for year-round use | JQ-A1–A6, A10; KC R7 |
| D3 | Built at construction: the pool structure and the pool mechanical room (with dehumidification inside it). Planned now: below-slab plumbing, air routes and an equipment delivery route | KM-E1–E5; CP3 Q78–Q84 |
| D4 | The interior basement stair is mandatory. The exterior basement entrance depends on cost, snow and moisture, and may be left out | JQ-F9; CP3 Q40, #58 |
| D5 | Elevator: reserve the space now, install it later. A stair lift is reserved too. Timing is reassessed later | JQ-F10; CP3 Q21, Q22 |
| D6 | Basement entertainment splits in two. (a) Jordan's whiskey lounge: bar, books, conversation. (b) Theatre plus gaming, with its own concessions. Plumbing is grouped where practical | JQ-B1, C1, C9; KC R1, R5, R6 |
| D7 | An accessible library with a window seat is preferred. Office shelving plus a basement library is acceptable | KC R3, R4; HS3 #22 |
| D8 | Garage: three individual bays preferred, two plus storage minimum. Indoor vehicle washing is accepted permanently. Drainage is in at move-in | JQ-D1, D5, D11; KC R14, R15, KM-C1, KM-C2 |
| D9 | The in-law suite becomes a separate, detached building later. Bedroom 2 is the interim option | JQ-G3, G5; CP3 Q23, #19 |
| D10 | The shop is Jordan's own project, planned in [`docs/shop/`](../shop/Shop-Base-Plan.md). The house plan coordinates only screening, services, a shared driveway approach and a utility trench (no tunnel). Solar and batteries go at the shop; no batteries in the house | JQ-E20–E24, F18; KC R12, R19 |
| D11 | Mechanical room: a larger room is accepted. No sink, bench or tool storage; storage for consumables. The network can live in it. Essential networking and smart wiring work at move-in | KM-A1–A4; KC R17, R18; CP3 Q39, Q65 |
| D12 | Ceilings: 9 ft finished as the baseline, 10 ft only where it doesn't affect the main floor. Decorative ceilings preferred. **The basement height is still open: see C1** | JQ-F3, F4; KC R20–R22 |
| D13 | No greywater reuse; rainwater collection for outdoor use stays high. A central, labelled plumbing manifold | KM-B2, KM-D4; HS3 Plumbing review |
| D14 | Costing: price the desired program first. Compare four program versions (minimum, comfortable, ideal, dream), and contractor versus owner-builder labour. No figures are kept in this repo | KC P1, P2, P4 |

## 3. Where the sources disagree

Each item needs a decision from Jordan and Kayla, or a confirmation of what the plan assumes. Record the answer in [`DECISIONS.md`](../../DECISIONS.md).

### C1. Basement ceiling: 9 ft or 10 ft?

**What the sources say**

- JQ-F1: 10 ft basement ceilings, for "feeling bigger". JQ-F2: a 9 ft 6 in compromise is "No".
- JQ-F3 ("Yes … ok to compromise to 9ft") answers a question about the **main floor**: "9 ft main-floor ceilings with select raised areas".
- KC R20 then applied 9 ft "throughout". R21 allows 10 ft where it helps, "unless [it] impacts main floor".
- **So the basement height is not settled.** Jordan's answers say 10 ft; the checkpoint says 9 ft.

**What it changes.** The model's own formulas (`models/house_lib.scad:110`, `:121`) give:

- floor-to-floor = basement ceiling + 1.75 ft;
- risers = ⌈floor-to-floor × 12 / 7.5⌉.

| Basement ceiling | Floor-to-floor | Stair risers |
|---|---|---|
| 9 ft | 10.75 ft | 18 |
| 10 ft | 11.75 ft | 19 |
| 12 ft (the current model) | 13.75 ft | 22 |

**Effect on the main floor.** The extra foot doesn't have to raise the main floor. With grade fixed below the main floor (`grade() = -2`, `models/house_lib.scad:109`), it goes into a 1 ft deeper dig. The main floor's height above grade stays the same.

**Cost on the structure side.** In round 3 the 10 ft basement put the ICF wall at 3.09 m, against the prescriptive table's 3.0 m. It needs an engineered wall, or 11.46 ft floor-to-floor instead (CS-01, [`DECISION-PACK.md:139`](../layout-options/round-3/DECISION-PACK.md)).

**A middle option.** Use a 9 ft basement, and lower the slab locally under the pool room and the theatre. That gives the 10 ft R21 wants where it adds something, without the taller wall everywhere. The local slab drops are an engineer item.

**Decide** (both): the basement ceiling height.

### C2. Pool: fully or partly recessed, and what size

**What the sources say**

- JQ-A8: "I want fully recessed, Kayla wants partial".
- KC R8: compare both, on cost and accessibility.
- CP3 Q78: the recessed foundation area is M-C.

**The options on the table**

| Source | Pool | How it sits |
|---|---|---|
| Pool study (PS) | EP515, 15 × 15 ft | 38 in below the floor, 12 in exposed, 45 in water; landing +12 in; 8 ft headroom over the platform at a 9 ft ceiling |
| Current model | 15 × 15 ft | Fully recessed: water 6 in below the deck, 4.5 ft deep (`models/foundation.scad:57`, `:61`, `:62`) |
| HS3 Wet rooms #28 | 12 × 24 ft preferred, 10 × 20 ft fallback | Weighed against the 15 × 15 modular study |

PC gives the areas: 10 × 20 = 200 sq ft and 12 × 24 = 288 sq ft, against 225 sq ft for 15 × 15.

**Decide before the foundation design** (both): the recess type and the pool size.

### C3. Theatre priority

**What the sources say**

- JQ-C2: "Mandatory with vaulted floor".
- KC R2: "to H maybe".
- HS3 #24: "H-F tentative … Confirm tiered floor interpretation".

**Already answered:** what "vaulted floor" means. JQ-C7, "Tiered seating? Yes", so it is a tiered floor.

**Timing**

- The space is reserved either way (CP3 Q32 RES).
- Tiers cast into the slab must be decided before the slab is designed. Tiers built up on top of it can wait. The current model casts them (`models/basement.scad:65`).

**Decide:** M or H, and cast-in tiers or built-up risers.

### C4. Formal dining room

- JQ-G6: "Important for holidays".
- HS3 #6 (H/M-C): "Separate room now flexible". It suggests testing:
  - dining in the library;
  - concealed craft storage;
  - expansion into the living room;
  - a convertible nook with an opaque partition.
- Gatherings: typically 8 people, occasionally 20 or more (HS3 Start).

**Decide:** separate dining room or expandable living/dining zone. Both use the revised capacity in §10.

### C5. Music room priority

- JQ-C20: "Very important".
- HS3 #25: P/L-F-C. CP3 Q34: RES.
- The R1–R22 reconciliation didn't cover it.

**Decide** its rank. The plan checks in §10 assume a sound-isolated room.

### C6. Gym priority and place

- JQ-C21: "Important, separate from pool, with little TV, treadmill".
- HS3 #26: L-F, with an attic, a temperature-controlled garage or stowable equipment in the guest room. CP3 Q36: FUT.

**Decide** its rank, and whether it gets a basement room.

### C7. How many pickup-length garage bays

- JQ-D2: "Min 1 (kayla), Jordan prefer 3".
- HS3 #52: "Pickup bay" (one).

This sets whether every bay or only one is pickup-deep.

### C8. Outdoor kitchen and BBQ: screened or open

- JQ-G20: "Screened".
- HS3 #57 (back patio): "BBQ and prep … Part covered, part open". CP3 Q56: RI.
- HS3 #56 still lists the screened porch as a "hot tub candidate". That no longer fits D2: the hot tub is attached to the basement pool (JQ-A10). The register needs updating.

### C9. Radiant floor heating: which areas

**What the sources say**

- JQ-F13 reads "No hydronic, Garage, Basement, Defer to Kayla for Master Suite, Front porch step, back patio, driveway".
- JQ-F14: "Boiler for floor heating". JQ-D9: garage in-floor heat, "Yes, since we have boiler".
- HS3 Water: warm floors for comfort, master suite H.

**The likely reading.** The leading "No" contradicts the rest of the answer. Read it as:

- hydronic floors in the garage and basement;
- snowmelt at the front step, back patio and driveway;
- master suite per Kayla.

**Confirm** (Jordan).

### C10. Smaller differences

| Topic | Jordan | Register | Note |
|---|---|---|---|
| Bar dishwasher | "Yes" (JQ-B17) | Drawer dishwasher P, rough-in yes (HS3 Wet rooms #23) | |
| Dumbwaiter | "No" (JQ-F11) | "Dumbwaiter optional" (HS3 Stacking, #48) | |
| Temperature control | By room and by floor, "BOTH" (JQ-F16) | Individual bedroom control P (V-A32) | |
| Walk-in closets | Separate (JQ-G14) | Shared dressing room with a physical division possible (HS3 #11) | Compatible, if the two closets are separate rooms |

### Settled since the questionnaire (no action)

- **Indoor vehicle washing:** Kayla had X. It is now accepted in the garage permanently (KM-C1 A; HS3 Systems GP8).
- **Exterior basement entrance:** Jordan had "preferred, depending on cost, moisture". It is now conditional (CP3 Q40 D).
- **Master tub versus early hot tub:** the tub is finished at move-in (JQ-G15; CP3 Q8).
- **Network room:** it goes in the utility room (JQ-F24; KC R17).

## 4. Jordan's requirements that the v3 register is missing

These answers are not in HS3 or CP3. Add them to the register before the plan is checked.

| Item | Requirement | Source |
|---|---|---|
| Basement fireplace | Preferred, for ambiance, in the lounge | JQ-C19 |
| Pool table | In the bar/library area. It needs the biggest clear floor zone in the basement; size it from the table maker's chart for the chosen table and cue length | JQ-C10 |
| Games table | Poker and board games, in the bar/library area | JQ-C11 |
| Bar | See the bar list below | JQ-B2–B22 |
| Hot tub | Custom built-in, 2–4 seats, at most 1 lounger, jets adjustable for pressure and direction. A waterfall linking pool and spa would be nice. Speakers maybe, no TV | JQ-A11–A15, A19 |
| Sauna | 2–4 people; type open (steam is possible from the boiler). Cold plunge optional | JQ-A21–A23 |
| Theatre | See the theatre list below | JQ-C3–C9, C14, C16, C17 |
| Central vacuum | Automatic sweep inlets and retractable hoses | JQ-F22, F23 |
| Snowmelt | Front step, back patio and driveway (see C9) | JQ-F13 |
| Garage | See the garage list below | JQ-D6, D14–D19, D24, D1 |
| Cooling | Multi-zone central air on each level, **must** | JQ-F15 |
| Smart home | See the smart-home list below | JQ-F25 |
| Fuel | Depends on the site: electricity yes, natural gas or propane | JQ-F12 |
| Cooking | Gas cooktop if gas is available, induction if not | JQ-G9 (V-B2–B4 still open) |

**Bar** (JQ-B2–B22)

- A straight bar at counter height, with 3–4 stools. No bartender station.
- Display for 12 bottles and storage for 12 more; an illuminated display is optional.
- A beer tap or kegerator and a soda fountain. They share CO₂ and line infrastructure.
- A bar dishwasher, and a freezer for clear ice.
- A full-height glass-front fridge, or an under-counter fridge if it has a solid door.
- No TV at the bar or visible from it.
- Open to the library seating. No walkout.

**Theatre** (JQ-C3–C9, C14, C16, C17)

- A screen of at least 120 in, probably a TV.
- 6–8 recliners in 2 rows of 3–4, plus one loveseat.
- 13.2- or 13.4-channel surround sound.
- Console and PC gaming in the theatre; the racing sim runs on that computer.
- Concessions: a popcorn machine, snack storage and a drinks station.

**Garage** (JQ-D1, D6, D14–D19, D24)

- Doors 8–9 ft high.
- EV charging (**must**), a pressure washer, tire storage on the walls, a basic workbench, and attic (roof) storage.
- No vehicle lift. No garage door to the basement.
- Oil and tire changes happen there only until the shop is built.

**Smart home** (JQ-F25)

- Outdoor smart lighting.
- Network cable throughout the house, and conduits for later runs.
- Power at the front door for a smart lock and doorbell.

## 5. The program, space by space

Condensed from HS3 Rooms (61 entries) as updated by CP3, with JQ added.

- **Priority ranks:** M mandatory, H high, P preferred, O optional, L luxury, U undecided, D depends.
- **Suffixes:** -F future, -C conditional.
- Timing codes are in §8.

### 5.1 Main floor

| # | Space | Rank | Brief |
|---|---|---|---|
| 1 | Kitchen with island | M | See the kitchen list below |
| 2 | Scullery / pantry | M | A separate service space: bulk food, flour and sugar containers, baking and frequent appliances. A grocery opening to the garage (H) |
| 3 | Coffee bar | M | Coffee maker, maybe espresso. Ice M, sink H, instant hot water H. Out of the cooking traffic |
| 4, 5 | Breakfast nook / keeping room | P | Keep at least one; an everyday table for 5–6 is essential. A combined nook and keeping room with 2–4 lounge seats is preferred. Morning light for the nook |
| 6 | Dining | H/M-C | See C4 |
| 7 | Living room | M | Six everyday seats. A gas or electric fireplace, no wood. TV clear of glare. Open to the kitchen is fine (JQ-G8) |
| 8 | Window seat | H | Preferably in the library; office, living room or master acceptable |
| 9 | Master bedroom | M | The cool, diffuse side (N or NE). Blackout. A dressing zone is acceptable |
| 10 | Master bathroom | M | See the master bathroom list below |
| 11, 12 | His and her walk-in closets | H | Separate closets (JQ-G14) |
| 13, 14 | Bedroom 2 / guest, with a full bath | M | Ensuite preferred. Room for a TV and a desk. The interim in-law option |
| 18 | Convertible flex room | P | Near the master. Craft or sitting room until needed |
| 20 | Master linen | P | Reach-in, in the closet or bath |
| 21 | Shared office | M | Two side-by-side workstations, no separation between them (JQ-G12, G13). Separable from the library by a sliding partition. Monitor glare comes first |
| 22 | Library | P | An early, accessible library with a window seat; otherwise office shelving plus a basement library |
| 31 | Laundry | M | See the laundry list below |
| 32 | Mudroom | H | A direct door to the garage (M). A route to the kitchen clear of the living spaces (H). Dog wash (RI or BAS). Clutter hidden from the foyer. No garbage inside |
| 33 | Powder room | H | On the arrival route, hidden from the entry and living room. Bidet M. Stacked over the basement bath (H) |
| 36 | Coat closet | M | Reach-in, by the front door |
| 37, 40 | Main linen; main cleaning closet | H; M | Vacuum and supplies, robot dock. Preferably outside the pantry |
| 45 | Foyer | M | Room for people arriving at once. May share the stair and elevator area |
| 46 | Basement stair | M | A wide route for furniture. Ready for a future stair lift |
| 48 | Elevator reserve | M | Lined up on every floor; storage until it is installed. Check the cab, door, approach, pit and overhead with a supplier |
| 59 | Command centre | M | In or beside the mudroom, on the passage to the foyer. Power and lighting M; a ~21 in display P. Mail, returns and the emergency binder |
| 15–17 | Bedrooms 3–4 and their bath | H/L; H/M-C | Future, on any floor. The bath is stacked over other plumbing rather than given a window |

**Kitchen (#1)**

- No island seating.
- The sink is on the perimeter, under a window, and never in the island. The dishwasher sits directly beside it.
- Protect the work aisles.
- Keep late sun off the worktops: an N-to-E exposure.
- Block the view of the kitchen from the living-room seats (HS3 Links, H).

**Master bathroom (#10)**

- The tub is finished at move-in.
- A curbless, doorless shower with a full-length bench, controls reachable from it, a tall head and a hand spray.
- Two separate sinks and a bidet (M).
- A separate toilet room (JQ-G17).
- Dry dressing and linen storage are possible.

**Laundry (#31)**

- Near the master bath, sharing a wet wall (H).
- A utility sink and a leak shutoff. Machines side by side.
- Winter drying.
- No through traffic, and clean clothes kept apart from mud and pets.

### 5.2 Basement

| # | Space | Rank | Brief |
|---|---|---|---|
| 23 | Whiskey lounge and bar | M-F | Jordan's room: whiskey, reading, conversation. The bar as in §4, the pool table and games table, and a fireplace (P). Dim or diffuse light is fine |
| 24 | Theatre and gaming | H-F (Jordan: M) | An interior room with full light control. Two tiered rows and concessions. Plumbing grouped with the bar (HS3 Links, P) |
| 25 | Music room | P/L-F-C (Jordan: very important) | Acoustics come first. Not shared with the gym or a bedroom |
| 26 | Gym | L-F (Jordan: important) | Apart from the pool and the theatre. A TV and a treadmill. Airflow matters more than a view |
| 28 | Pool and hot tub | Jordan M-F / Kayla L-F | Together, year-round. The recess is open (C2). The sauna (M-F) can be a prefab unit on the pool deck (KC R10). Moisture control first |
| 29 | Pool full bath | M-F-C | A large shower, a separate toilet room, a vanity and changing space. A direct door to the pool, plus dry access from the basement side. Can serve as #34 |
| 30 | Pool linen and laundry | H-F-C | Towels and a return. A compact laundry is optional |
| 34 | Basement bath | M-F | At least a half bath; can share the pool bath. Under the powder room |
| 35 | General storage | M-F | Working at move-in. Not in the mechanical room |
| 38, 41 | Basement linen; basement cleaning closet | P; P-F | Kept apart from each other |
| 49 | Mechanical / utility | M | See the mechanical list below |
| 50 | Network function | M | In the utility room or elsewhere; essential networking works at move-in |
| 51 | Network closet | O-F | Only if coverage needs it |
| 58 | Exterior basement entrance | D | See D4 |
| 60 | Cat litter | H | See the cat litter list below |
| 61 | Emergency shelter | M | An interior room, quick to reach from the stair. Chairs, a portable toilet, and supplies for 72 hours at least (a week preferred) |
| 27 | Craft / hobby | P/L | Future. An accessible attic is possible |

**Mechanical / utility (#49)**

- A larger room, with service access and clearances.
- A floor drain and a waterproof floor.
- Noise separation from the bedrooms and the entertainment rooms.
- Placed for efficient pipe runs. HS3 Tradeoffs says to test it under the main wet group and nearer the service entry.
- Pool equipment is separate.

**Cat litter (#60)**

- For four cats. Basement preferred, with a possible spot on the main floor too.
- Kept apart from sleeping areas, food, clean laundry, the pool and entertainment rooms.
- Odour and tracking control.
- A dog barrier.

### 5.3 Garage, outside and other buildings

| # | Space | Rank | Brief |
|---|---|---|---|
| 52 | Garage | M | D8 and §4. Side-facing preferred; the driveway doesn't pass the bedrooms. Test two vehicles with doors and trunks open. Grocery link to the scullery (H) |
| 44 | Garbage staging | U | In the garage's odour zone or an outside enclosure, with recycling. Reachable without moving cars; room to clean bins. Never inside the mudroom |
| 53 | Usable attic | U | Possibly an accessible craft room, music room, gym or storage |
| 54 | Dog run | P-F | See the dog run list below |
| 55 | Covered front porch | H | A sheltered entry with seating (FIN) |
| 56 | Screened porch | P-F | Bistro seating. The shell comes first (Q54) |
| 57 | Back patio | H-F | Lounge chairs, a loveseat, a BBQ and prep. Part covered, part open. The BBQ may be screened (C8) |
| 19 | In-law suite | U; detached H | Later. A compact, accessible home away from the master; an attached version is secondary. The repo already holds reference images for a separate small house (`docs/small_house/`) |
| 39, 42, 47 | Upper linen, cleaning closet and stair | P-C, P-F-C, M-C | Only if an upper floor is built. JQ-G1: an upper floor for optional spaces only |
| — | Shop | Separate project | See D10 |
| — | Visiting RV | — | A 30 A outlet only; no dedicated pad (KM-C3; KC R16) |

**Dog run (#54)**

- For three medium dogs. Natural grass.
- A secure enclosure with an outside maintenance gate.
- A partial roof or a deep overhang.
- Near the mudroom, laundry or garage, not off the front porch.
- Water nearby.

## 6. Light and exposure

From HS3 Sun and LS. The compass points are candidates; check them against the real site.

| Space | Exposure |
|---|---|
| Kitchen | N to SE. Keep W and SW sun off the worktops |
| Nook | E to S, morning light. Shield seated eyes from low morning sun |
| Living room | Even light (N, SE, S). Glare caution W and SW for the TV |
| Master bedroom | The cool side, N or NE. Caution E, SW and W |
| Bedrooms 2–3 | N, NE or E, morning. Avoid W |
| Office | Bright and diffuse, N or NE. Avoid W |
| Library | Bright and diffuse, N or NE; S with glare caution. Avoid W |
| Back patio | SE to SW sun, with shade |
| Theatre | Interior, no daylight |
| Lounge, music room, pool | Diffuse light or none |

## 7. Systems

### 7.1 Heating and cooling

- A boiler for in-floor heat, geothermal if feasible; otherwise flexible (JQ-F14).
- Hydronic floors and snowmelt as read in C9.
- Multi-zone central air on each level, **must** (JQ-F15).
- Controls by room and by floor (JQ-F16). Independent control for the master suite and the in-law suite is M (V-A31, V-A34).
- A heated garage: gas, not electric, with in-floor heat from the boiler (JQ-D8, D9). Heat and drainage are in at move-in (HS3 Jordan).

### 7.2 Water

**Supply and treatment**

- Well and softener, M. Salt storage easy to reach.
- Dedicated drinking lines and unsoftened irrigation are to be considered. Treatment depends on the water tests (HS3 Water).

**Hot water**

- Tankless plus a storage or backup tank (JQ-F17; HS3 Water).
- Wait targets (HS3 Water):
  - kitchen and master, about 15 s;
  - other fixtures, under 30 s;
  - laundry and mudroom, 30–60 s.
- Recirculation is triggered on demand (manual or smart), not by schedule or occupancy.
- Check the targets against the run lengths when the plan is checked. Option H's longest run, water heater to kitchen sink, was 83.1 ft ([`DECISION-PACK.md:89`](../layout-options/round-3/DECISION-PACK.md)).
- Size for two showers back to back, or at once if possible (HS3 Water).

**Leak protection** (HS3 Plumbing review B1–B12)

- An automatic whole-house shutoff (H).
- Sensors: under sinks (M); at the pool equipment (M); at appliances, toilets and water treatment (H).
- Remote alerts and remote shutoff (H).
- Waterproofing under water-connected appliances (M).

**Manifold and access** (KM-B2; HS3 Plumbing review A5–A10)

- A central, labelled manifold.
- Accessible chases, and connections reachable without removing cabinets.
- No plumbing in exterior walls.
- Photograph concealed plumbing before the walls close.

**Outages and emergency storage**

- During an outage, keep drinking water and toilets at the least (KM-B3).
- The emergency cistern depends on well yield, cost and engineering (KM-B1; CP3 Q62). It may go in the shop (JQ-E18), not the garage (JQ-D20).

**Outside** (HS3 Systems EX9, EX10)

- Freeze-protected hose bibs on every side, plus the driveway, both porches and the main garden areas (M).
- Plumbed pet water (H).

### 7.3 Wastewater

**Septic** (HS3 Plumbing review C1–C4; KM-C4)

- A private septic system is likely. Plan it for the most people the house may ever hold, with an allowance for a future suite (P).
- The shop gets a toilet and sink, no shower. It shares the house septic if feasible.

**Basement drainage** (KM-D1, D2)

- Gravity drainage and a basement sewage pump are both acceptable, with backup and monitoring.
- Backup and monitoring can mean a generator connection, battery backup, phone alerts, and a second pump where it makes sense.
- High-water alarms and accessible cleanouts are M.

**Discharge routes**

- Softener discharge is left to the designer (KM-D3).
- Garage drainage must cope with snowmelt, hosing down, boots, vehicles, dogs and occasional mechanical work (KM-C2).
- A pool drainage and backwash review is M.
- **Where garage, vehicle-wash, softener and pool water may go (septic or elsewhere) is for the plumbing code and the septic designer: needs a code check.**

### 7.4 Power, network and smart home

- **Power:** on the grid, with backup. A standby generator later. Solar and batteries only at the shop; none in the house (JQ-F18–F20; KC R19).
- **Network:** hardwired, with the house network in the utility room and more at the shop (JQ-F24). Essential networking works at move-in (CP3 Q39).
- **Smart home:** wiring finished at move-in, devices roughed in (CP3 Q64, Q65), plus the list in §4.
- **Vehicles:** EV charging in the garage (JQ-D19). A 30 A RV outlet (KM-C3).

### 7.5 Whole-house ventilation (Step 11A, provisional)

**Mandatory**

- Mechanical fresh air (V-A1).
- Radon mitigation provisions (V-A13).
- CO₂ monitoring (V-A8).
- Bedroom windows that open and meet egress (V-A19).
- Insect screens (V-A22).
- Window controls within reach, with motorized operators for windows out of reach (V-A24, A25).
- Fresh air without opening windows, and without letting in bugs (V-A26, A27).
- Windows and intakes placed away from outdoor smells (V-A28).
- Temperature control by floor, by major zone, for the master suite and for the in-law suite (V-A29–A31, A34).
- Filters easy to reach (V-A41).

**High priority**

- Good filtration, with extra for pet hair and dander (V-A4, A5).
- Wildfire smoke protection (V-A6).
- Indoor air-quality and radon monitoring (V-A7, A14).
- Humidification and dehumidification if needed (V-A15, A16).
- Opening windows and cross-ventilation (V-A18, A20), including windows that can stay open in light rain (V-A21).
- Bedrooms kept cooler than the living areas (V-A35).
- Ceiling fans (V-A37).
- Essential ventilation during outages (V-A42).

**Other**

- HRV or ERV: depends (V-A2, A3).
- The pool area needs humidity monitoring and its own humidity control (M; V-A9, A17).

### 7.6 Kitchen ventilation (Step 11B)

The earlier blanket response covered Q78–85 only. See [Kayla's B1–56 choices](Step-11-2026-12-16.md) for the following layout questions.

1. **Cooking fuel:** gas (B2), induction (B3) or both (B4). Jordan: gas if available, otherwise induction (JQ-G9).
2. **Hood:** concealed in cabinetry (B5), decorative (B6), recessed in the ceiling (B7) or downdraft (B8).
3. **Cooktop wall:** an exterior wall (B16), an interior wall with a short duct (B17), or a duct through the roof (B18).
4. **The one exterior wall** (B56): which comes first — the sink, the cooktop, both, workflow, or redesign first. This one shapes the floor plan, because the sink under a window is already mandatory (HS3 Wet rooms #1).
5. **Make-up air** (B23, B24): it depends on hood size and how airtight the house is. The mechanical designer sizes it; it needs a code check.

Use the same brief for the scullery, beverage station, odour control and cooling.

## 8. Construction phasing: move-in or later

Timing is separate from priority (CP3): a mandatory item can still be built years after move-in.

| Code | Meaning |
|---|---|
| FIN | Complete at move-in |
| BAS | Basic finish, upgraded later |
| SHELL | Built, interior unfinished |
| RI | Rough-in only |
| RES | Space reserved |
| FUT | Later |
| D | Depends |

**FIN (complete at move-in)**

- Kitchen (Q1).
- Window seating and built-ins (Q7).
- Master tub (Q8).
- Bedroom 2 ensuite (Q10).
- Garage floor drainage (Q50).
- Covered front porch (Q53).
- Smart-home wiring (Q65).
- FIN or BAS: office built-ins (Q13), mudroom cabinetry (Q18), and garage walls and heat (Q48, Q49).
- FIN or FUT: dining built-ins (Q4).

**BAS (basic finish)**

- Scullery cabinetry (Q2).
- Beverage station (Q3).
- Master closet cabinetry (Q9).
- Convertible flex room (Q15).
- Command centre (Q20).
- Emergency shelter (Q37).
- Cat litter (Q38, BAS or SHELL).
- Dog wash (Q19, RI or BAS).
- Back patio (Q55, RES or BAS).
- Exterior lighting (Q63, BAS or RI).

**SHELL (built, interior unfinished)**

- Network space (Q39), with essential networking working.
- Pool room structure (Q41).
- Pool mechanical room, with space for dehumidification (Q42).
- Future bedrooms 3–4 and their bath (Q11, Q12: SHELL or D). The bath is likely roughed in, with a chase if the ducts wait.
- Elevator (Q21, RES or SHELL).
- Usable attic (Q24, D or SHELL).
- Screened porch (Q54): foundation, floor and roof, or the full enclosure.

**RI (rough-in only)**

- Second laundry appliance (Q17).
- Basement bath (Q28).
- Wet bar (Q31).
- Pool bath (Q43) and pool laundry (Q44).
- Garage utility sink (Q52).
- Outdoor kitchen and BBQ (Q56).
- Smart-home devices (Q64).

**RES (space reserved)**

- Library shelving (Q14, RES or FUT).
- Stair lift (Q22).
- General storage (Q29).
- Whiskey lounge (Q30).
- Theatre and gaming (Q32).
- Music room (Q34).
- Dog run (Q57).

**FUT (later)**

- The detached in-law suite (Q23).
- Basement flooring and partitions (Q26, Q27).
- Theatre soundproofing (Q33).
- Hobby room (Q35).
- Gym (Q36).
- Pool, hot tub and sauna (Q45–Q47), and the permanent pool finishes (Q82).
- Garage storage systems (Q51).
- Catio, fencing and landscaping (Q58–Q60).
- Generator (Q61).

**D (depends)**

- Fireplaces (Q5, Q6).
- Laundry cabinetry (Q16).
- Decorative ceilings (Q25).
- Exterior basement entrance (Q40).
- Emergency cistern (Q62).
- Fit-out of bedrooms 3–4 (Q66–Q68, Q70–Q73).
- Access order (Q74–Q77): stair lift before the elevator, elevator before the entertainment rooms, an accessible route before the pool, and an interim shelter on the main floor.
- A temporary cover over the pool recess (Q83).

**Pool provisions at first construction.** These are Q78–Q85, accepted at the recommended ranks:

| Provision | Rank |
|---|---|
| The recessed foundation area, if selected | M-C |
| Below-slab plumbing | M |
| Electrical capacity, reserved | H |
| Air and dehumidification routes, reserved | M |
| Permanent pool finishes | FUT |
| A temporary engineered cover | D |
| An equipment delivery route that doesn't rely on the exterior stair | M |
| Hot tub before the pool | O |

**After move-in** (JQ-H11; CP3): the basement, then the shop, then the pool.

At move-in the basement is unfinished, apart from the emergency shelter and the litter area (JQ-H10; CP3).

> **Daily-use items in an unfinished basement depend on the stair until the elevator is in.** That means the cat litter and the shelter. HS3 Tradeoffs asks for Q74–Q77 to be settled first. #60 already allows a second litter spot on the main floor.

## 9. What the first build includes

From KC P3, without figures.

**In the first build**

- Site clearing and grading. A site needing little clearing is preferred.
- Utility connections.
- Design, engineering, permits and inspections.
- The house and attached garage, the well, the septic and the driveway. The driveway is at least graded, drained and gravelled.
- The main appliances only, with no second machines.
- Essential cabinetry. Library shelving is optional.
- The front porch.
- The pool's structural provisions (D3).
- The elevator shaft. Reserve and shell options are both kept open.

**Later, or separate projects**

- The elevator itself.
- The standby generator.
- Landscaping, except major items such as a shade tree.
- The screened porch beyond its shell (priced separately).
- The shop.
- The pool, hot tub and sauna.

## 10. Checks for the Plan7Architect plan

When the plan arrives, an agent checks it against this list before anything is modelled.

- Each check names its source and rank.
- A failed check means one of two things: the plan changes, or Jordan and Kayla drop the requirement and log it in [`DECISIONS.md`](../../DECISIONS.md).

### Main floor

1. The kitchen sink is on an exterior wall under a window, not in the island. The dishwasher is directly beside it. *(HS3 Wet rooms #1, M)*
2. The island has no seating. *(HS3 #1, M)*
3. The cooktop sits where the hood duct can reach outside; the route is marked. *(V-B16–B19, open)*
4. The kitchen can't be seen from the living-room seats. *(HS3 Links, H)*
5. The scullery has a grocery opening to the garage. *(HS3 Links, H)*
6. The mudroom:
   1. has a direct door to the garage *(M)*;
   2. connects to the kitchen without crossing a living space *(H)*;
   3. is hidden from the foyer *(H)*;
   4. has no garbage inside *(X)*.
7. The command centre is in or beside the mudroom, on the passage to the foyer. *(HS3 Links, H)*
8. The laundry shares a wet wall with the master bath, or sits right next to it. *(HS3 Links/Stacking, H)*
9. The powder room is on the arrival route, out of sight of the entry and living room, and stacked over the basement bath. *(HS3 #33, Stacking, H)*
10. The master suite has:
    1. two separate walk-in closets;
    2. a separate toilet room;
    3. a tub;
    4. a curbless shower with a bench;
    5. two sinks.

    *(JQ-G14, G17, G15; HS3 Wet rooms #10)*
11. Bedroom 2 has a full bath, preferably an ensuite. *(HS3 #13, #14, M)*
12. The office holds two side-by-side workstations, and the library can be closed off with a sliding partition. *(HS3 #21, M)*
13. The library is on the main floor with a window seat. If not, the fallback in KC R3/R4 (office shelving plus a basement library) is recorded in `DECISIONS.md`. *(HS3 #8, #22)*
14. Test 6–8 formal seats, 10–12 expanded and 20+ across gathering spaces. Keep an accessible route outside in both arrangements. *(E148–159)*
15. The living room seats six and has a gas or electric fireplace. *(HS3 #7; JQ-G18)*
16. There is at least one of a nook or keeping room, with a table for 5–6. *(HS3 #4, #5)*
17. Coat closet and porch:
    1. a reach-in coat closet at the front door *(HS3 #36, M)*;
    2. a covered front porch *(HS3 #55)*.
18. The elevator reserve lines up on every floor, beside the stair and foyer. *(HS3 #48, M)*
19. The basement stair is wide enough for furniture and suits a future stair lift. *(HS3 #46, M)*
20. Ceilings are 9 ft and consistent. *(KC R20; JQ-F3, F4)*
21. The garage has:
    1. three bays with individual doors 8–9 ft high;
    2. at least one bay pickup-deep;
    3. side-facing doors;
    4. no driveway past the bedrooms;
    5. a garbage enclosure reachable without moving cars;
    6. no door to the basement.

    *(JQ-D1, D2, D5, D6, D24; HS3 #44, #52, Tradeoffs)*
22. Every bedroom has an opening window that meets egress. Rooms have cross-ventilation where possible. *(V-A19, M; V-A20, H)*
23. The dog run is reached from the mudroom, laundry or garage side, not from the front porch. *(HS3 #54)*

### Basement

24. The pool and hot tub sit together. *(HS3 #28; JQ-A10; KC R10; HS3 #29)*
    1. There is room for a prefab sauna on the deck.
    2. The pool bath has a direct pool door and dry access from the basement.
25. The pool mechanical room is separate, with space for dehumidification. *(CP3 Q42, Q84; KM-E2)*
    1. Equipment can be delivered without the exterior stair.
26. The whiskey lounge holds the straight bar, library seating, a fireplace, the pool table and the games table. *(JQ-B1, B3–B5, C10, C11, C19; HS3 #23)*
27. The theatre is interior. *(JQ-C2–C9; HS3 #24, Links)*
    1. Two tiered rows of 3–4 seats plus a loveseat.
    2. A screen of at least 120 in.
    3. Concessions, with plumbing grouped with the bar.
28. The music room is sound-isolated (rank per C5). *(JQ-C20; HS3 #25)*
29. The gym is apart from the pool and the theatre (rank per C6). *(JQ-C21; HS3 #26)*
30. The mechanical room is placed for short hot-water runs. *(HS3 Tradeoffs, Systems MR5–MR23, #50)*
    1. It has a floor drain.
    2. It is not next to the bedrooms or the theatre.
    3. It holds the network function.
31. General storage is apart from the mechanical room. The emergency shelter is an interior room near the stair. *(HS3 #35, #61, Links)*
32. The cat litter area meets the separation rules in §5.2. *(HS3 #60, Links)*
33. The basement bath sits below the powder room. *(HS3 Stacking, H)*
34. The exterior basement entrance is shown only if it is kept. *(CP3 Q40)*
35. Any basement bedroom has an egress window, and its window well is clear of decks. *(code check)*

### Site

36. The shop sits behind the garage, screened. *(JQ-E20–E24)*
    1. It is 50–100 ft from the house.
    2. It shares road access, split off the main driveway.
    3. A utility trench joins it to the house.
37. A visiting RV gets a 30 A outlet, with no dedicated pad. *(KM-C3; KC R16)*

## 11. What the models must change when the plan arrives

| Item | Current model (Nov 2026) | Program |
|---|---|---|
| Basement height | 12 ft: 13.75 ft floor-to-floor (`models/house_lib.scad:107`, `:110`) | 9 or 10 ft (C1) |
| Main-floor ceilings | 31 rooms at 10 ft. Great room, kitchen/dining, foyer, den and scullery at 12 ft (`models/main_floor.scad:49`, `:75–79`) | 9 ft, consistent |
| Garage | 24.3 × 34.2 ft, side-loaded through one 16 ft door and one 9 ft door (`models/main_floor.scad:47`, `:117–118`) | Three individual doors, 8–9 ft high; pickup depth per C7 |
| Elevator | None in `models/` (Option H had a 6 × 7 ft reserve) | A reserve lined up on every floor |
| Exterior basement stair | Modelled, 19 risers (`models/foundation.scad:134–138`) | Conditional (Q40) |
| Pool | 15 × 15 ft, fully recessed, 4.5 ft deep (`models/foundation.scad:57–62`) | Recess and size per C2 |
| Spa | 8 × 8 ft 2 in, sharing the pool's south wall (`models/foundation.scad:58`) | Custom, 2–4 seats, attached to the pool |
| Sauna | None | A prefab unit on the pool deck, for 2–4 people |
| Whiskey lounge and bar | None; the basement has a LIVING ROOM (`models/basement.scad`) | Lounge, bar, pool table, games table, fireplace |
| Theatre | Tiered (`models/basement.scad:65`) | Two tiered rows plus concessions; cast or built-up per C3 |

The SCAD workflow, and the rule to wait for the final plan, are in `AGENTS.md`.

## 12. Items for the engineer, and code checks

None of these is decided here.

**For a licensed Alberta engineer**

- The basement wall height: CS-01 in round 3, plus C1.
- Local slab drops for the pool or theatre, if chosen.
- The pool: its shell, the recessed foundation area, below-slab plumbing, the hot tub shell, and any temporary cover over the recess (Q83).
- Theatre tiers, if cast in.
- The elevator: the pit, pit drain and overhead, and the framed floor openings.
- Truss design for storage in the garage attic.
- Garage in-floor heat and drains.
- Radon mitigation under the slab.

**For the plumbing code and the septic designer**

- Where the garage drains, vehicle-wash water, softener discharge and pool backwash may go: needs a plumbing-code and septic-designer check.

**For other code checks**

- Kitchen make-up air: needs a code check.
- Boiler, water-heater and gas-appliance venting: needs a B149 check.
- Electrical service size for the future pool, EV charging and elevator: needs a CEC check.

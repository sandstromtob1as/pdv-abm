# ODD Model Specification: University Firearm PDV Incident Agent-Based Model (NetLogo 7.0.4)

**Protocol Standard:** ODD (Overview, Design concepts, and Details), second update (Grimm et al., 2020)  
**Target Implementation Platform:** NetLogo 7.0.4 (`.nlogox` XML model format; pure built-in NetLogo primitives, no external extensions required)  
**Scenario:** Single perpetrator conducting an Ongoing Lethal Violence in a Public Environment (*Pågående dödligt våld i publik miljö*, PDV) attack with a firearm inside a Swedish university building  
**Primary Policy Sources:**
- **Authority Policy Document (`[AUTH]`):** `Policies/Authority_PDV_policies.pdf` (excerpt of Swedish multi-agency PDV guidance, 42 PDF pages corresponding to printed document pages 5, 9–11, 13–16, 19–22, 25–52, 65–66).
- **Civilian Policy Document (`[CIV]`):** `Policies/Civilian_PDV_Policies.pdf` (*Terrorattentat och annat väpnat våld – så här kan du agera*, 1 page).

---

## Traceability & Citation Conventions

Every behavioral rule, structural property, entity, and parameter in this specification carries an explicit traceability tag:

| Tag Format | Meaning | Notes |
|---|---|---|
| `[AUTH, p. X (PDF Y)]` | Directly grounded in `Policies/Authority_PDV_policies.pdf` | `p. X` is the printed page number in the document header; `(PDF Y)` is the 1-indexed page in the attached PDF file (provided because the attached PDF is an excerpt with non-contiguous printed page numbers). |
| `[CIV, p. 1]` | Directly grounded in `Policies/Civilian_PDV_Policies.pdf` | Printed page 1 and PDF page 1 coincide. |
| `[AMBIGUITY-XX]` | Modeling assumption, operationalization, or quantitative parameter **not explicitly stated** in either policy document | Numbered sequentially (`[AMBIGUITY-01]`–`[AMBIGUITY-38]`) and cataloged in full in **Appendix A (Complete Ambiguity Registry)** with default values, rationale, and sensitivity ranges. |

### Scope Alignment & Out-of-Scope Policy Elements
The prompt specifies **one perpetrator attacking a university with a firearm**. Accordingly, the following policy elements present in the source PDFs are explicitly out of scope for this model:
- Multiple perpetrators, coordinated secondary attacks at remote locations, vehicle-ramming attacks, explosives/IEDs, and National Bomb Squad (*Nationella bombskyddet*) procedures `[AUTH, p. 13–14 (PDF 5–6); p. 37 (PDF 25); p. 45 (PDF 33); p. 65–66 (PDF 41–42)]`. (Note: the civilian advice to remain alert for secondary hazards `[CIV, p. 1]` is reflected only via post-exit exterior dispersal away from doorways under `civ-avoid-crowds?`.)
- Firefighting, structural collapse, and vehicle extrication (`brandsläckning`, `byggnadsras`, `losstagning`) `[AUTH, p. 21 (PDF 11); p. 52 (PDF 40)]`.
- Phase 6 long-term societal normalization (`normaliserande åtgärder`), forensic crime-scene investigation (`förundersökning`/`bevissäkring`), national NOA/Säkerhetspolisen escalation, public-transit network shutdowns beyond the campus perimeter, media management, and multi-hospital allocation keys (`fördelningsnyckel`) beyond ambulance handover `[AUTH, p. 20 (PDF 10); p. 22 (PDF 12); p. 25 (PDF 13); p. 27 (PDF 15); p. 52 (PDF 40)]`.

---

## 1. Purpose and Patterns

### 1.1 Purpose
The purpose of this agent-based model (ABM) is **comparative policy evaluation and spatial vulnerability analysis** of a firearm PDV incident at a university carried out by a single perpetrator `[AUTH, p. 5 (PDF 1); p. 13–14 (PDF 5–6)]`. Specifically, the model is designed to evaluate:
1. How individual **civilian self-protection policies** (*Fly – Sök skydd – Larma* and supporting guidance `[CIV, p. 1]`) affect survival, injury rates, evacuation times, and police neutralization speed when toggled independently or in combination.
2. How individual **multi-agency authority response policies** (SOS Alarm 112 prioritization and live intel relay, Rakel windshield reporting, covered staging/security, immediate active police entry, perimeter cordoning/VMA, Fire/Rescue facilitation, dynamic Hot/Warm/Cold zoning with joint extraction, and physiological triage/`<C>A` hemorrhage care `[AUTH, p. 9–11 (PDF 2–4); p. 19–22 (PDF 9–12); p. 25–52 (PDF 13–40)]`) affect casualty survival and incident resolution time.
3. How **architectural corridor geometry**—comparing two controlled university floor plans with an identical Big Social Area leading into either a **Straight Corridor (Map A)** or a **Crooked Corridor with Recessed Alcoves (Map B)**—interacts with civilian and authority policies (e.g., sightlines, cover/hiding effectiveness, room search clearance, and Warm-Zone rescue).

The model is built for **reproducible computational experimentation** (supporting exact PRNG seeding via NetLogo 7.0.4 `random-seed` and BehaviorSpace factorial sweeps) rather than point-prediction of a specific historical event `[AMBIGUITY-01]`.

### 1.2 Patterns for Model Evaluation
Following Pattern-Oriented Modeling (Grimm et al., 2020), the model's structural realism is evaluated against seven qualitative and semi-quantitative patterns documented in the policy sources:
1. **Acute Duration Pattern:** Active lethal violence in most PDV incidents concludes within 15 minutes (900 seconds), typically only when interrupted by responders rather than voluntarily by the perpetrator `[AUTH, p. 5 (PDF 1); p. 9 (PDF 2); p. 13 (PDF 5); p. 38 (PDF 26)]`.
2. **Active vs. Freeze-the-Scene Mortality Contrast:** Adopting a passive "freeze the scene" (*frysa läget*) posture leads to substantially higher fatalities and injuries than immediate independent police entry (*självständigt agerande* to interrupt the violence) `[AUTH, p. 32 (PDF 20); p. 35, 37–38 (PDF 23, 25–26)]`.
3. **Live 112 Intelligence Tracking Effect:** Continuous relaying of structured incoming 112 calls (as in the 2015 Kronan school attack in Trollhättan) reduces police search time and accelerates threat neutralization `[AUTH, p. 15 (PDF 7)]` `[CIV, p. 1]`.
4. **Severe Trauma & Rapid Care-Chain Sensitivity:** Firearm PDV attacks produce a high burden of severe torso/vascular casualties whose survival strongly depends on rapid bleeding/airway control (`<C>A`), Warm-Zone extraction (*tillräckligt säkert*), triage, and rapid hospital transport `[AUTH, p. 5 (PDF 1); p. 48–51 (PDF 36–39)]`.
5. **Communication & Network Degradation Pattern:** Non-essential civilian mobile calls congest the cellular network, delaying vital 112 calls; unconfirmed rumors degrade situational awareness; and mis-indexing delays Fire/Rescue mobilization (as in Kronan 2015) `[CIV, p. 1]` `[AUTH, p. 15 (PDF 7); p. 28–30 (PDF 16–18)]`.
6. **Concealment & Acoustic Compromise Pattern:** Hiding in alcoves or locked rooms protects civilians who cannot flee, whereas unsilenced mobile phones or incoming calls into the risk area reveal hidden positions to the perpetrator `[CIV, p. 1]`.
7. **Sightline Geometry Contrast Pattern:** Long uninterrupted sightlines in a straight corridor expose fleeing civilians to sustained fire while aiding long-range visual acquisition, whereas bends and recessed alcoves break line of sight, improving local civilian concealment while increasing responder clearing complexity `[AMBIGUITY-02]`.

---

## 2. Entities, State Variables, and Scales

### 2.1 Spatial and Temporal Scales (NetLogo 7.0.4 World)
- **Target Format:** NetLogo 7.0.4 (`.nlogox`), 2D discrete patch grid with continuous turtle coordinates (`xcor`, `ycor`).
- **World Dimensions:** `min-pxcor = 0`, `max-pxcor = 79` (80 patches wide); `min-pycor = 0`, `max-pycor = 49` (50 patches tall); total = 4,000 patches `[AMBIGUITY-01]`.
- **World Wrapping:** `world-wrapping-x = false`, `world-wrapping-y = false` (bounded non-toroidal campus environment) `[AMBIGUITY-01]`.
- **Spatial Resolution:** `1 patch = 1.0 m × 1.0 m` (world represents an `80 m × 50 m` university building and surrounding exterior campus/road staging area) `[AMBIGUITY-01]`.
- **Temporal Resolution:** `1 tick = 1.0 second` of real time `[AMBIGUITY-02]`.
- **Simulation Horizon:** Default `max-ticks = 1200` (20 minutes), chosen to comfortably cover the empirical `< 15 minute` active-violence duration `[AUTH, p. 5 (PDF 1); p. 13 (PDF 5)]` plus post-neutralization casualty extraction and ambulance transport `[AMBIGUITY-02]`.

### 2.2 Global Variables and NetLogo 7.0.4 Interface Controls

#### A. Interface Switches — Map & Reproducibility (2 Switches + 4 Inputs/Sliders)
| NetLogo Identifier | Widget Type | Domain / Default | Purpose & Traceability |
|---|---|---|---|
| `use-crooked-corridor?` | Switch | `true` / `false` (default `false`) | `false` = Map A (Straight Corridor); `true` = Map B (Crooked Corridor with Alcoves) (prompt requirement). |
| `use-fixed-seed?` | Switch | `true` / `false` (default `true`) | `true` = set deterministic PRNG via `random-seed seed-value`; `false` = draw `new-seed` and store in `active-seed` (prompt requirement). |
| `seed-value` | Input (Number) | Integer `0..999999` (default `42`) | User-selected random seed for reproducible NetLogo 7.0.4 runs `[AMBIGUITY-03]`. |
| `num-civilians` | Slider | `40..200`, step `10` (default `120`) | Initial indoor civilian population (students & university staff) `[AMBIGUITY-04]`. |
| `bystander-arrival-rate` | Slider | `0.00..0.50`, step `0.05` (default `0.15`) | Poisson/Bernoulli per-tick probability of an approaching student entering the outdoor campus boundary (up to `max-bystanders = 30`) `[AMBIGUITY-05]`. |
| `max-ticks` | Slider | `600..1800`, step `60` (default `1200`) | Hard upper tick limit (`1200` s = 20 min) `[AMBIGUITY-02]`. |

#### B. Interface Switches — Civilian Policy Rules (14 Switches, all default `true`)
| NetLogo Switch | Policy Rule Represented | Behavior When `true` (Policy ON) | Behavior When `false` (Policy OFF) | Traceability |
|---|---|---|---|---|
| `civ-immediate-action?` | Act immediately (`agera direkt`) | `reaction-delay = 0` ticks upon perceiving threat. | Normalcy-bias freeze delay `UniformInt(5, 15)` ticks before acting `[AMBIGUITY-06]`. | `[CIV, p. 1]` |
| `civ-flee?` | Flee (`fly`) | Actively evacuate toward safest reachable known exit when path is unobstructed. | Do not self-initiate fleeing (shelter if `civ-seek-shelter?` is ON, else mill/freeze unless ordered by authorities). | `[CIV, p. 1]` |
| `civ-avoid-crowds?` | Avoid crowds (`undvik folksamlingar`) & post-exit dispersal | Penalize crowded patches/exits during exit selection and move ≥ 12 m clear of exits once outside. | Pure shortest-path exit choice without crowd penalty; cluster near exterior exits (`2–5 m` outside) `[AMBIGUITY-07]`. | `[CIV, p. 1]` |
| `civ-seek-shelter?` | Seek shelter (`sök skydd`) | When fleeing is blocked/unsafe, move to cover, alcove, or lockable classroom, stay calm, and monitor cues to reassess. | Do not seek cover/alcoves or lock classroom doors; attempt exposed flight or freeze in place `[AMBIGUITY-08]`. | `[CIV, p. 1]` |
| `civ-silence-phones?` | Silence phone & do not call people in risk area | Hiding civilians set `phone-silenced? = true`; no civilians place calls to persons inside the risk zone. | Hiding civilians leave phones audible (`phone-silenced? = false`) and face periodic incoming ring events that reveal their position to perpetrator `[AMBIGUITY-09]`. | `[CIV, p. 1]` |
| `civ-structured-112-alarm?` | Alert 112 with actionable details (`larma`) | Aware civilians call 112 with weapon type, count (`1`), appearance, and exact last-seen patch (`structured? = true`). | Delayed/sparse 112 calls containing vague/incomplete info lacking weapon or exact patch coordinates (`structured? = false`) `[AMBIGUITY-10]`. | `[CIV, p. 1]` |
| `civ-warn-others?` | Warn others in danger (`varna`) | Aware civilians verbally warn unaware civilians within hearing radius. | Civilians do not actively warn peers (others rely only on direct sensory cues or VMA/authority warnings). | `[CIV, p. 1]` |
| `civ-help-others?` | Help those in need (`hjälp`) | Uninjured civilians assist nearby Yellow-injured peers (boosting speed) or pull nearby Red-injured peers behind adjacent cover/alcove if not under immediate fire. | Solo self-evacuation only; civilians do not slow down to assist injured peers `[AMBIGUITY-11]`. | `[CIV, p. 1]` |
| `civ-avoid-network-overload?` | Avoid unnecessary calls | Civilians make only vital 112 calls; cellular load stays below congestion threshold. | Aware/evacuated civilians place non-essential personal calls, raising `network-load` and causing probabilistic 112 call delays/drops `[AMBIGUITY-12]`. | `[CIV, p. 1]` |
| `civ-follow-authority-orders?` | Follow authority instructions | 95% compliance with Police/Fire/EMS evacuation, shelter-in-place (`inrymning`), door-unlock, and cordon commands `[AMBIGUITY-13]`. | 35% compliance; civilians hesitate, ignore perimeter cordons, or delay unlocking doors when cleared `[AMBIGUITY-13]`. | `[CIV, p. 1]` |
| `civ-no-unconfirmed-info?` | Do not share unconfirmed information | Civilians only report/relay directly observed perpetrator positions. | Panicked civilians generate/relay false/stale perpetrator sightings (`rumor`) to peers and 112, misdirecting fleeing and adding noise to police intel `[AMBIGUITY-14]`. | `[CIV, p. 1]` `[AUTH, p. 15 (PDF 7); p. 30 (PDF 18)]` |
| `civ-empty-hands-for-police?` | Keep hands empty for police | `hands-empty? = true`; police immediately verify civilian status (`0` tick delay). | `hands-empty? = false` for 70% of civilians; police incur `2`-tick visual verification delay per encountered indoor civilian `[AMBIGUITY-15]`. | `[CIV, p. 1]` |
| `civ-know-emergency-exits?` | Note emergency exits in advance | Civilians initialize `known-exits` with all 4 building exits (`[0 1 2 3]`). | Civilians initialize `known-exits` with Main West Entrance `[0]` only, learning other exits only via direct sight (`≤ 10 m`), peer warning, or authority orders `[AMBIGUITY-16]`. | `[CIV, p. 1]` |
| `civ-report-suspicious-early?` | Report suspicious weapons early | Civilians spotting the approaching armed perpetrator before first shot immediately call 112 (`pre-shot alarm`). | Civilians only initiate 112 calls after the first gunshot is fired or seen `[AMBIGUITY-17]`. | `[CIV, p. 1]` |

#### C. Interface Switches — Authority Policy Rules (9 Switches, all default `true`)
| NetLogo Switch | Policy Rule Represented | Behavior When `true` (Policy ON) | Behavior When `false` (Policy OFF) | Traceability |
|---|---|---|---|---|
| `auth-prio-dispatch-all-agencies?` | Early PDV indexing, *prio-prio-linjen*, simultaneous multi-agency dispatch | SOS Alarm recognizes PDV on first structured call (or 2nd panic call), immediately dispatches Police, Fire/Rescue, and EMS simultaneously via *medlyssning*/*prio-prio-linjen*. | Incident initially mis-indexed as routine assault (`normalinsats`), adding `+45 s` police dispatch lag and withholding Fire/Rescue until first unit confirms PDV on scene (Kronan lesson) `[AMBIGUITY-18]`. | `[AUTH, p. 15–16 (PDF 7–8); p. 22 (PDF 12); p. 28–30 (PDF 16–18)]` |
| `auth-relay-live-112-updates?` | Live 112 intelligence relay to responding units | SOS Alarm relays every verified new 112 perpetrator sighting to Police via Rakel within `5 s`, updating `intel-perp-patch` in real time. | Police receive only initial building location (`(10, 24)`); must locate perpetrator purely by physical search and audio/visual cues `[AMBIGUITY-19]`. | `[AUTH, p. 15 (PDF 7); p. 28–29 (PDF 16–17)]` |
| `auth-windshield-and-rakel?` | Open windshield report (*vindruterapport*) & Rakel shared picture (*samlad lägesbild*) | First arriving unit conducts `5 s` standoff check and broadcasts open windshield report on shared Rakel/RAPS talkgroup without waiting for acknowledgment, establishing joint command & shared picture immediately. | No shared Rakel broadcast; each agency forms isolated picture with `+60 s` inter-agency coordination delay until physical face-to-face link-up `[AMBIGUITY-20]`. | `[AUTH, p. 25 (PDF 13); p. 29 (PDF 17); p. 31–32 (PDF 19–20); p. 41–46 (PDF 29–34)]` |
| `auth-safe-approach-and-security?` | Covered staging (*fordonsplacering*), standoff stop, pair/trio work, security lookout (*säkerhetsfunktion*) | Units stage outside direct main-entrance LoS (`(4, 14)` / `(4, 34)`), advance in pairs/trios, and assign security lookout/armed protection to extraction teams & CCP (suppressing ambush risk). | Units approach directly along open main axis `(4, 24)` in LoS of main entrance (risking perpetrator fire) and operate without lookout/pair cohesion penalty `[AMBIGUITY-21]`. | `[AUTH, p. 32–33 (PDF 20–21); p. 35–36 (PDF 23–24); p. 42, 45 (PDF 30, 33)]` |
| `auth-immediate-police-entry?` | Immediate independent active police entry (*självständigt agerande* to interrupt violence) | First police pair enters building immediately upon arrival (`+10 s` gear/entry prep) to confront/neutralize perpetrator without stopping for single casualties. | Legacy "freeze the scene" (*frysa läget*) posture: first police unit holds at outer perimeter for `180 s` (3 min) awaiting reinforcements/command before entering `[AMBIGUITY-22]`. | `[AUTH, p. 20 (PDF 10); p. 25 (PDF 13); p. 32 (PDF 20); p. 35, 37–38, 40 (PDF 23, 25–26, 28)]` |
| `auth-cordon-and-vma-warning?` | Perimeter cordon (*spärra av*), active evacuation/shelter orders, and VMA/SMS alert | Police/Fire cordon exterior approaches to turn away incoming bystanders, issue indoor/exterior evacuation & shelter directives, and trigger VMA/SMS alert `60 s` after PDV confirmation (alerting unaware civilians). | No active perimeter cordon (incoming bystanders keep walking into campus) and no VMA/SMS broadcast `[AMBIGUITY-23]`. | `[AUTH, p. 21 (PDF 11); p. 25 (PDF 13); p. 35–36, 39 (PDF 23–24, 27); p. 52 (PDF 40)]` |
| `auth-fire-facilitate-police?` | Fire/Rescue facilitation (blueprints *ritningar*, breaching *dörrforcering*, witness relay) | Once Fire arrives & links via Rakel/scene, Police receive floor blueprints (full corridor/alcove clearing speed `1.0×`), relayed witness sightings, and `3 s` assisted breaching on locked doors. | Police clear unfamiliar corridor bends/alcoves at `0.75×` speed and require `12 s` to manually force locked doors `[AMBIGUITY-24]`. | `[AUTH, p. 21 (PDF 11); p. 38 (PDF 26)]` |
| `auth-warm-zone-joint-extraction?` | Dynamic Hot/Warm/Cold zoning & joint Warm-Zone extraction (*varm zon* / *tillräckligt säkert*) | Sectors cleared behind advancing Police become Warm Zone (`zone = "warm"`); joint Fire+EMS teams (`samarbetsgrupper`) enter Warm Zone to extract casualties to inner cover (`tillfälligt skydd`) or Outer CCP while threat is still active elsewhere. | Traditional Cold-Zone-only rescue: Fire and EMS remain outside in Cold Zone until perpetrator is neutralized and building is declared fully Cold `[AMBIGUITY-25]`. | `[AUTH, p. 9–11 (PDF 2–4); p. 44–45 (PDF 32–33); p. 48–49 (PDF 36–37)]` |
| `auth-triage-and-c-abcde-care?` | Medical direction decision, physiological triage (*sållningstriage*), rapid `<C>A` care & prioritized transport | Early medical direction activates physiological triage (Red before Yellow; deceased untouched), rapid `15 s` `<C>A` bleeding/airway control by EMS/Fire/Police, and scoop-and-run prioritized ambulance transport. | No triage (nearest injured served first, including time wasted checking deceased `5 s`), slow `45 s` full stabilization before moving, and unprioritized FIFO ambulance loading `[AMBIGUITY-26]`. | `[AUTH, p. 20–21 (PDF 10–11); p. 25 (PDF 13); p. 40 (PDF 28); p. 47–51 (PDF 35–39)]` |

#### D. Internal Global State Variables (`globals`)
| Variable | Type | Meaning |
|---|---|---|
| `active-seed` | Integer | Actual PRNG seed used for the current run (enables reproducing non-fixed runs). |
| `attack-started?`, `attack-start-tick` | Boolean, Integer | Whether first shot was fired and at which tick (`-1` initially). |
| `perpetrator-neutralized?`, `neutralized-tick` | Boolean, Integer | Whether perpetrator is incapacitated and tick of neutralization (`-1` initially). |
| `first-112-tick`, `pdv-confirmed-tick` | Integer, Integer | Tick of first connected 112 call and tick when SOS Alarm confirms PDV classification (`-1` initially). |
| `police-dispatch-tick`, `fire-dispatch-tick`, `ems-dispatch-tick` | Integer | Scheduled dispatch ticks for each agency (`-1` until scheduled). |
| `police-wave1-arrived?`, `police-wave2-arrived?`, `fire-arrived?`, `ems-wave1-arrived?`, `ems-wave2-arrived?` | Boolean | Arrival flags for all responder waves. |
| `first-arrival-tick`, `two-agencies-arrived-tick`, `fire-blueprints-shared?` | Integer, Integer, Boolean | Timestamps for windshield/joint-command scheduling and Fire→Police blueprint transfer flag. |
| `windshield-report-sent?`, `windshield-report-tick` | Boolean, Integer | Whether open Rakel windshield report has been broadcast `[AUTH, p. 32 (PDF 20)]`. |
| `joint-command-established?`, `medical-direction-active?` | Boolean | Status of joint command post (`ledningsplats`) and medical direction decision (`medicinskt inriktningsbeslut`) `[AUTH, p. 42, 48 (PDF 30, 36)]`. |
| `vma-sent?`, `vma-sent-tick` | Boolean, Integer | Whether VMA/SMS public warning has been issued (`vma-sent-tick = pdv-confirmed-tick + 60` when enabled) `[AUTH, p. 39 (PDF 27)]`. |
| `network-load`, `network-capacity`, `active-112-calls` | Float, Float, Integer | Current active mobile calls (`non-essential + active-112-calls`) vs local cell capacity (`40` `[AMBIGUITY-12]`); `active-112-calls` resets to `0` at start of Step 3 and increments per connected call attempt that tick. |
| `calls-112-connected`, `calls-112-dropped`, `structured-112-count`, `vague-112-count`, `rumor-calls-112` | Integer | Diagnostics tracking 112 connection volume, structured vs vague call counts (for SOS indexing), and rumor contamination. |
| `pending-112-relays` | List of 3-element Lists | Queue of `[delivery-tick sighted-patch is-rumor?]` tuples awaiting `5 s` SOS→Rakel relay to Police. |
| `intel-perp-patch`, `intel-perp-tick`, `intel-is-rumor?` | Patch/`nobody`, Integer, Boolean | Authorities' current shared best estimate of perpetrator patch, timestamp, and whether contaminated by unconfirmed rumor. |
| `last-bfs-intel-patch`, `last-bfs-perp-patch` | Patch/`nobody` | Cached patches to avoid redundant BFS recomputations. |
| `max-bystanders`, `bystanders-spawned`, `bystanders-turned-away` | Integer | Cap (`30` `[AMBIGUITY-05]`), count spawned, and count turned back by perimeter cordons. |
| `ambulances-available`, `ambulance-return-queue` | Integer, List of Integers | Number of ambulances ready at Outer CCP (`0` at `t=0`; `+2` on EMS Wave 1 arrival, `+2` on EMS Wave 2 arrival; total fleet `4` `[AMBIGUITY-27]`) and list of return ticks for ambulances in transit to/from hospital. |
| `casualties-treated-ca`, `casualties-at-ccp`, `casualties-in-hospital`, `phone-compromise-events` | Integer | Care-chain throughput counters (`vårdkedjan` Steps 1–3) and count of phone-ring concealment compromises. |
| `total-shots-fired`, `responder-casualties` | Integer | Combat and responder safety outcome metrics. |
| `exit-patches-list` | List of 4 Patch-Sets | Patch-sets for Exit 0 (West Main), Exit 1 (North Social), Exit 2 (South Social), Exit 3 (East Corridor). |
| `ccp-patch`, `command-patch`, `staging-north-patch`, `staging-south-patch`, `staging-exposed-patch` | Patch | Key exterior operational coordinates (Section 2.5). |

### 2.3 Patch Entity (`patches-own`)
Each `1 m × 1 m` patch stores static architectural attributes, dynamic operational zone state, and navigation distance fields:

| Variable | Type / Domain | Meaning |
|---|---|---|
| `space-type` | String: `"outdoor"`, `"wall"`, `"social"`, `"corridor"`, `"room"`, `"alcove"`, `"door"`, `"exit"`, `"cover"` | Architectural patch classification (`"wall"` and `"cover"` are non-walkable; `"cover"` provides ballistic cover & blocks LoS like low-to-head-height structural pillars/café counters `[AMBIGUITY-01]`). |
| `room-id` | Integer (`0..6`) | Classroom identifier (`1..3` North rooms N1–N3, `4..6` South rooms S1–S3; `0` otherwise). |
| `alcove-id` | Integer (`0..4`) | Alcove identifier (`1..4` in Map B; `0` otherwise). |
| `exit-id` | Integer (`-1..3`) | Exit identifier (`0` West Main, `1` North Social, `2` South Social, `3` East Corridor; `-1` non-exit). |
| `is-indoor?` | Boolean | `true` for `"social"`, `"corridor"`, `"room"`, `"alcove"`, `"door"`, `"exit"`; `false` for `"outdoor"`, `"wall"`, `"cover"`. |
| `is-walkable?` | Boolean | `true` if `space-type` is not `"wall"` and not `"cover"`. |
| `door-locked?` | Boolean | Applies to `space-type = "door"`; `true` when sheltered civilians barricade/lock the classroom door `[AMBIGUITY-08]`. |
| `door-breached?` | Boolean | `true` once forced open by perpetrator or Fire/Police; cannot be relocked. |
| `zone` | String: `"cold"`, `"warm"`, `"hot"` | Dynamic Swedish PDV zone classification (`kall`, `varm`, `het zon`) `[AUTH, p. 11 (PDF 4); p. 44–45 (PDF 32–33)]`. |
| `police-cleared?` | Boolean | `true` once an active Police entry unit has visually swept this patch since perpetrator last passed through. |
| `corridor-guarded?` | Boolean | `true` if within police security coverage or Warm-Zone corridor protection `[AUTH, p. 49 (PDF 37)]`. |
| `cordoned?` | Boolean | `true` on exterior perimeter patches actively guarded by Police/Fire when `auth-cordon-and-vma-warning? = true`. |
| `dist-exit-0`, `dist-exit-1`, `dist-exit-2`, `dist-exit-3` | Float (or `9999`) | Static BFS walking distances (meters) to Exits 0–3, precomputed in `setup`. |
| `dist-ccp` | Float (or `9999`) | Static BFS walking distance to Outer Casualty Collection Point `ccp-patch` (`(4, 14)`). |
| `dist-shelter` | Float (or `9999`) | Static BFS walking distance to nearest shelter patch (`"alcove"`, `"room"` interior, or patch adjacent to `"cover"`). |
| `dist-perp-actual` | Float (or `9999`) | Dynamic BFS walking distance to the perpetrator's actual current patch (updated when perpetrator moves ≥ 2 m). |
| `dist-perp-intel` | Float (or `9999`) | Dynamic BFS walking distance to `intel-perp-patch` (used by Police entry teams to navigate cleanly around crooked bends). |
| `local-crowd` | Integer | Count of standing/moving alive civilians on this patch and its 8 Moore neighbors (updated each tick for crowd avoidance & congestion). |

### 2.4 Agent Breeds and State Variables

#### Breed 1: `civilians` (`civilian`)
Represents university students, faculty/staff inside the building at `t = 0`, plus late-arriving outdoor bystanders.

| Variable | Type / Domain | Meaning & Traceability |
|---|---|---|
| `civ-origin` | String: `"indoor"`, `"bystander"` | Initial indoor occupant vs late-arriving outdoor student `[AMBIGUITY-05]`. |
| `health-state` | String: `"uninjured"`, `"yellow"`, `"red"`, `"deceased"` | Physiological status: uninjured, moderate/ambulatory (`yellow`), severe/non-ambulatory catastrophic bleeding (`red`), or dead (`deceased`) `[AUTH, p. 48, 50 (PDF 36, 38)]` `[AMBIGUITY-28]`. |
| `survival-timer` | Float (seconds) | Remaining time before death for `"yellow"` / `"red"` casualties; `-1` if uninjured or in hospital `[AMBIGUITY-28]`. |
| `deterioration-rate` | Float (per tick) | Per-tick decrement of `survival-timer`: `1.0` untreated; `0.30` (Red) / `0.10` (Yellow) after `<C>A`; `0.15` (Red) / `0.05` (Yellow) after full `<C>ABCDE` `[AMBIGUITY-29]`. |
| `ca-treated?`, `full-abcde-treated?` | Boolean | Whether rapid `<C>A` bleeding/airway care and full `<C>ABCDE` stabilization have been performed `[AUTH, p. 50 (PDF 38)]`. |
| `triaged?` | Boolean | Whether formally sorted by physiological triage (`sållningstriage`) `[AUTH, p. 48, 50 (PDF 36, 38)]`. |
| `evacuated?`, `at-ccp?`, `in-hospital?`, `preventable-death?` | Boolean | Care-chain & evacuation completion flags (`evacuated?` = safely outdoors ≥ 3 m from building; `at-ccp?` = at Outer CCP; `in-hospital?` = loaded on departing ambulance; `preventable-death?` = `true` if initially `"red"`/`"yellow"` and died when `survival-timer <= 0`). |
| `injury-tick`, `ca-tick`, `hospital-tick` | Integer (`-1` initially) | Timestamps of gunshot wound, `<C>A` intervention, and ambulance hospital departure (used to compute `mean-time-to-ca` and `mean-time-to-hospital`). |
| `aware?`, `aware-tick` | Boolean, Integer | Whether civilian perceives the PDV threat and tick of awareness. |
| `reaction-delay` | Integer (ticks) | Remaining freeze ticks before taking protective action (`0` if `civ-immediate-action? = true`) `[CIV, p. 1]` `[AMBIGUITY-06]`. |
| `action-state` | String: `"normal"`, `"fleeing"`, `"sheltering"`, `"hidden"`, `"helping"`, `"waiting-rescue"`, `"being-carried"`, `"evacuated"`, `"turned-away"`, `"deceased"` | Current behavioral state. |
| `known-exits` | List of Integers | Exit IDs known to this civilian (`[0 1 2 3]` if `civ-know-emergency-exits? = true`; `[0]` otherwise) `[CIV, p. 1]` `[AMBIGUITY-16]`. |
| `chosen-exit` | Integer (`-1..3`) | Currently selected target exit ID. |
| `phone-silenced?` | Boolean | `true` when hiding and `civ-silence-phones? = true`; `false` exposes civilian to audible incoming phone rings `[CIV, p. 1]` `[AMBIGUITY-09]`. |
| `phone-ring-cooldown` | Integer | Ticks until next possible accidental ring event (when unsilenced & hiding). |
| `called-112?`, `call-112-retry-timer` | Boolean, Integer | Tracks whether civilian has connected a 112 call or is retrying after network drop `[CIV, p. 1]`. |
| `making-nonessential-call?`, `nonessential-call-timer` | Boolean, Integer | Tracks non-essential mobile calls that add to `network-load` when `civ-avoid-network-overload? = false` `[CIV, p. 1]` `[AMBIGUITY-12]`. |
| `last-seen-perp-patch`, `last-seen-perp-tick` | Patch/`nobody`, Integer | Direct visual observation of perpetrator (used for structured 112 calls and threat avoidance). |
| `rumor-perp-patch` | Patch/`nobody` | False/stale perpetrator location when `civ-no-unconfirmed-info? = false` `[CIV, p. 1]` `[AMBIGUITY-14]`. |
| `hands-empty?` | Boolean | `true` if `civ-empty-hands-for-police? = true`; otherwise `false` with probability `0.70` `[CIV, p. 1]` `[AMBIGUITY-15]`. |
| `police-verified?` | Boolean | `true` once police have checked this civilian's hands (prevents repeat identification delays). |
| `base-speed` | Float (m/tick) | Individual running speed drawn from `Uniform(2.6, 3.6)` m/s; walking speed is `0.45 * base-speed` `[AMBIGUITY-30]`. |
| `helping-target`, `being-helped-by`, `carried-by` | Agent/`nobody` | Mutual reference pointers for peer assistance (`civ-help-others?`) or responder casualty extraction. |
| `shelter-target-patch` | Patch/`nobody` | Selected cover/alcove/classroom patch while moving to shelter. |

#### Breed 2: `perpetrators` (`perpetrator`)
Single active shooter armed with a semi-automatic firearm (`count perpetrators = 1`) `[AUTH, p. 14 (PDF 6); p. 66 (PDF 42)]`.

| Variable | Type / Domain | Meaning & Traceability |
|---|---|---|
| `status` | String: `"approaching"`, `"active"`, `"reloading"`, `"neutralized"` | Current operational state. |
| `health` | Float (`100` initially) | Neutralized when `health <= 0` `[AMBIGUITY-31]`. |
| `ammo-in-mag`, `mag-size` | Integer (`30`, `30`) | Magazine capacity (`30` rounds, typical assault rifle/carbine per `[AUTH, p. 66 (PDF 42)]`) `[AMBIGUITY-32]`. |
| `reload-timer` | Integer (ticks) | Remaining reload ticks (`4 s` reload time `[AMBIGUITY-32]`). |
| `move-speed` | Float (`1.6` m/s) | Deliberate hunting/advancing speed while aiming/scanning `[AMBIGUITY-32]`. |
| `phase` | String: `"approach"`, `"social-sweep"`, `"corridor-sweep"`, `"investigate-sound"` | High-level tactical sweep phase. |
| `target-patch` | Patch/`nobody` | Current movement waypoint or investigated sound patch (e.g., phone ring). |
| `sweep-waypoints` | List of Patches | Ordered list of architectural sweep waypoints (Social Area quadrants -> Corridor Portal -> Corridor segments -> East Exit). |
| `breach-timer`, `breaching-door-patch` | Integer, Patch/`nobody` | Tracks door-forcing progress (`15 s` `[AMBIGUITY-33]`) if perpetrator hears an unsilenced phone inside a locked classroom. |
| `shots-this-tick` | Integer | Shots fired in current tick (`0..2`, max 2 aimed shots/s `[AMBIGUITY-32]`). |

#### Breed 3: `police-units` (`police-unit`)
Armed Swedish police officers arriving in tactical patrol pairs (`Wave 1 = 2` officers, `Wave 2 = 4` officers, total `6` officers `[AMBIGUITY-34]`) `[AUTH, p. 20 (PDF 10); p. 35–38 (PDF 23–26)]`.

| Variable | Type / Domain | Meaning & Traceability |
|---|---|---|
| `unit-id`, `pair-id` | Integer, Integer | Officer ID and tactical pair assignment (`arbeta i par` `[AUTH, p. 35 (PDF 23)]`). |
| `role` | String: `"entry"`, `"corridor-guard"`, `"cordon"`, `"ccp-guard"` | Tactical assignment (`entry` = active shooter neutralization; `corridor-guard` = securing cleared Warm Zone corridor `[AUTH, p. 49 (PDF 37)]`; `cordon` = perimeter control; `ccp-guard` = static armed guard at CCP/command `[AUTH, p. 42, 45 (PDF 30, 33)]`). |
| `status` | String: `"staging"`, `"waiting-freeze"`, `"advancing"`, `"engaging"`, `"clearing"`, `"treating"`, `"guarding"`, `"incapacitated"` | Current tactical state. |
| `health` | Float (`100` initially) | Officer health (can be injured if perpetrator returns fire or if approaching exposed without cover `[AUTH, p. 32 (PDF 20)]`). |
| `prep-timer` | Integer | Initial arrival staging/standoff check timer (`5 s` standoff + `5 s` gear prep = `10 s`, or `180 s` if `auth-immediate-police-entry? = false`) `[AMBIGUITY-22]`. |
| `id-delay-timer` | Integer | Pause ticks incurred when encountering a civilian with `hands-empty? = false` `[CIV, p. 1]` `[AMBIGUITY-15]`. |
| `breach-timer`, `first-aid-timer` | Integer | Timers for door breaching and post-threat `<C>A` care (`S-<C>ABCDE` `[AUTH, p. 20 (PDF 10)]`). |
| `search-waypoints` | List of Patches | Systematic clearing waypoints through Social Area, Corridor, Alcoves, and Classrooms. |
| `target-patch`, `assigned-casualty` | Patch/`nobody`, Agent/`nobody` | Current movement target or casualty being aided. |
| `move-speed` | Float (`2.2` m/s) | Tactical advance speed (modified by `0.75×` during unfamiliar corridor search if `auth-fire-facilitate-police? = false`) `[AMBIGUITY-24]`. |

#### Breed 4: `fire-units` (`fire-unit`)
Municipal Fire & Rescue personnel (`1` crew = `5` firefighters arriving together `[AMBIGUITY-35]`) `[AUTH, p. 21 (PDF 11); p. 49 (PDF 37)]`.

| Variable | Type / Domain | Meaning & Traceability |
|---|---|---|
| `unit-id`, `team-id` | Integer, Integer | Firefighter ID and joint extraction team assignment (`samarbetsgrupp` `[AUTH, p. 49 (PDF 37)]`). |
| `role` | String: `"cordon-warn"`, `"breach-support"`, `"warm-extract"`, `"lookout"` | Operational task (`lookout` = dedicated security observer `säkerhetsfunktion` with whistle warning when `auth-safe-approach-and-security? = true` `[AUTH, p. 36 (PDF 24); p. 49 (PDF 37)]`). |
| `status` | String: `"staging"`, `"cordoning"`, `"moving-to-casualty"`, `"treating-ca"`, `"carrying-casualty"`, `"supporting-police"`, `"retreating"`, `"incapacitated"` | Current state (`retreating` triggered if Warm Zone reverts to Hot Zone `[AUTH, p. 44 (PDF 32)]`). |
| `health` | Float (`100` initially) | Responder health. |
| `carrying-casualty` | Agent/`nobody` | Casualty currently being transported to inner temporary shelter or Outer CCP. |
| `care-timer` | Integer | Remaining ticks for `<C>A` intervention (`15 s`) or stabilization (`45 s` when triage/CA policy OFF). |
| `target-patch` | Patch/`nobody` | Current navigation target. |
| `move-speed` | Float (`2.4` m/s unloaded; `1.3` m/s carrying) | Movement speed `[AMBIGUITY-35]`. |

#### Breed 5: `ems-units` (`ems-unit`)
Prehospital healthcare / ambulance personnel (`4` paramedics from 2 initial ambulances + `4` from 2 follow-up ambulances, `8` total `[AMBIGUITY-36]`) `[AUTH, p. 21–22 (PDF 11–12); p. 48–51 (PDF 36–39)]`.

| Variable | Type / Domain | Meaning & Traceability |
|---|---|---|
| `unit-id`, `team-id` | Integer, Integer | Medic ID and team assignment. |
| `role` | String: `"medical-lead"`, `"ccp-care"`, `"warm-extract"` | `medical-lead` establishes prehospital command & medical direction decision (`medicinskt inriktningsbeslut`); `ccp-care` performs triage & `<C>ABCDE` at Outer CCP + ambulance loading; `warm-extract` embeds in joint Fire+EMS Warm-Zone extraction team `[AUTH, p. 49–50 (PDF 37–38)]`. |
| `status` | String: `"staging"`, `"triaging"`, `"treating"`, `"moving-to-casualty"`, `"carrying-casualty"`, `"loading-ambulance"`, `"retreating"`, `"incapacitated"` | Current operational state. |
| `health` | Float (`100` initially) | Responder health. |
| `assigned-casualty`, `carrying-casualty` | Agent/`nobody` | Casualty currently under care or extraction. |
| `care-timer` | Integer | Remaining ticks for triage (`5 s`), `<C>A` (`15 s`), or full `<C>ABCDE` (`30 s` at CCP; `45 s` if policy OFF) `[AMBIGUITY-26]`. |
| `target-patch` | Patch/`nobody` | Current target patch. |
| `move-speed` | Float (`2.4` m/s unloaded; `1.3` m/s carrying) | Movement speed `[AMBIGUITY-36]`. |

---

### 2.5 Comparative Spatial Specification: Map A vs. Map B

Both university maps share the **exact same `80 × 50` world**, **exact same outer building envelope (`pxcor 10..71, pycor 7..42`)**, **100% identical Big Social Area**, **100% identical 4 exit locations and widths (10 exit patches)**, **exact same 6 classrooms (12 doorway patches)**, and **exact same outdoor staging/command/CCP coordinates** `[AMBIGUITY-01]`. Only the corridor wing geometry (`pxcor 34..70, pycor 8..41`) swaps when `use-crooked-corridor?` is toggled.

#### Shared Architectural & Exterior Coordinates (Identical in Map A and Map B)
1. **Exterior Campus (`space-type = "outdoor"`):** All patches outside `pxcor 10..71, pycor 7..42`.
   - **West Road & Staging Plaza (`pxcor 0..9, pycor 0..49`):**
     - `staging-south-patch = patch 4 14` — Covered staging (`brytpunkt`), Joint Command Post (`command-patch = patch 4 14`), and Outer Casualty Collection Point (`ccp-patch = patch 4 14`, with ambulance loading bays at `pxcor 2..5, pycor 12..16`) — **shielded from direct LoS through the Main Entrance** `[AUTH, p. 33 (PDF 21); p. 42 (PDF 30)]`.
     - `staging-north-patch = patch 4 34` — Secondary covered approach/cordon point (also outside direct Main Entrance LoS).
     - `staging-exposed-patch = patch 4 24` — Exposed open plaza directly aligned with Main Entrance `(10, 23..26)`; used **only** when `auth-safe-approach-and-security? = false` `[AUTH, p. 32–33 (PDF 20–21)]`.
     - Responder spawn entry edge: `patch 0 14` (covered approach) or `patch 0 24` (exposed approach).
     - Late-arriving bystander spawn edges: random patch on West edge (`pxcor = 0, pycor 10..38`), North edge (`pxcor 12..30, pycor = 49`), or South edge (`pxcor 12..30, pycor = 0`).
2. **Outer Building Envelope (`space-type = "wall"`):** Initially fill `pxcor 10..71, pycor 7..42` with `"wall"`, then carve interior regions below.
3. **Big Social Area (`space-type = "social"`, 716 walkable + 32 cover = 748 m²):**
   - Interior rectangle: `pxcor 11..32, pycor 8..41`.
   - Six identical interior architectural cover islands (`space-type = "cover"`, blocking LoS & bullets):
     - 4 structural columns (`2 × 2` each): `(16..17, 15..16)`, `(16..17, 33..34)`, `(26..27, 15..16)`, `(26..27, 33..34)`.
     - 2 central café/information counter islands (`2 × 4` each): `(21..22, 18..21)` and `(21..22, 28..31)`.
4. **Four Building Exits (`space-type = "exit"`, 10 patches total):**
   - **Exit 0 (Main West Entrance, 4 m wide):** `pxcor = 10, pycor = 23..26` (`exit-id = 0`).
   - **Exit 1 (North Social Emergency Exit, 2 m wide):** `pxcor = 20..21, pycor = 42` (`exit-id = 1`).
   - **Exit 2 (South Social Emergency Exit, 2 m wide):** `pxcor = 20..21, pycor = 7` (`exit-id = 2`).
   - **Exit 3 (East Corridor Emergency Exit, 2 m wide):** `pxcor = 71, pycor = 24..25` (`exit-id = 3`).
5. **Corridor Portal (`space-type = "corridor"`):** `pxcor = 33, pycor = 23..26` (4 m wide open transition from Big Social Area into Corridor Wing).

#### Map A (`use-crooked-corridor? = false`) — Straight Corridor Wing
- **Straight Corridor (`space-type = "corridor"`, 4 m wide, unobstructed 38 m east-west sightline):**
  - `pxcor 34..70, pycor 23..26` (148 patches + 4 portal patches = 152 m²).
- **Alcoves:** None (`0` patches).
- **6 Classrooms (`space-type = "room"`, total 612 m²) & 6 Lockable Doors (`space-type = "door"`, 2 m wide each):**
  - **Room N1 (`room-id = 1`):** `pxcor 34..44, pycor 28..36` (99 m²); Door at `pxcor 38..39, pycor = 27`.
  - **Room N2 (`room-id = 2`):** `pxcor 46..57, pycor 28..36` (108 m²); Door at `pxcor 51..52, pycor = 27`.
  - **Room N3 (`room-id = 3`):** `pxcor 59..69, pycor 28..36` (99 m²); Door at `pxcor 63..64, pycor = 27`.
  - **Room S1 (`room-id = 4`):** `pxcor 34..44, pycor 13..21` (99 m²); Door at `pxcor 38..39, pycor = 22`.
  - **Room S2 (`room-id = 5`):** `pxcor 46..57, pycor 13..21` (108 m²); Door at `pxcor 51..52, pycor = 22`.
  - **Room S3 (`room-id = 6`):** `pxcor 59..69, pycor 13..21` (99 m²); Door at `pxcor 63..64, pycor = 22`.

#### Map B (`use-crooked-corridor? = true`) — Crooked Corridor with Recessed Alcoves
- **Crooked Corridor (`space-type = "corridor"`, uniform 4 m width, 3 dog-leg bends breaking all end-to-end sightlines; 244 patches + 4 portal = 248 m²):**
  - Segment 1 (East from portal): `pxcor 34..43, pycor 23..26`
  - Bend 1 (North): `pxcor 40..43, pycor 27..32`
  - Segment 2 (Upper East leg): `pxcor 44..56, pycor 29..32`
  - Bend 2 (South): `pxcor 53..56, pycor 17..28`
  - Segment 3 (Lower East leg): `pxcor 57..66, pycor 17..20`
  - Bend 3 (North): `pxcor 63..66, pycor 21..26`
  - Segment 4 (East exit stub): `pxcor 67..70, pycor 23..26`
- **4 Recessed Alcoves (`space-type = "alcove"`, 6 m² each, total 24 m²; all separated from classrooms by ≥ 1 wall patch):**
  - **Alcove 1 (`alcove-id = 1`):** `pxcor 35..37, pycor 21..22` (recessed south of Segment 1).
  - **Alcove 2 (`alcove-id = 2`):** `pxcor 45..47, pycor 33..34` (recessed north of Segment 2).
  - **Alcove 3 (`alcove-id = 3`):** `pxcor 51..52, pycor 23..25` (recessed west of Bend 2).
  - **Alcove 4 (`alcove-id = 4`):** `pxcor 59..61, pycor 15..16` (recessed south of Segment 3).
- **6 Classrooms (`space-type = "room"`, total 490 m²) & 6 Lockable Doors (`space-type = "door"`, 2 m wide each):**
  - **Room N1 (`room-id = 1`):** `pxcor 34..38, pycor 28..41` (70 m²); Door at `pxcor = 39, pycor 30..31`.
  - **Room N2 (`room-id = 2`):** `pxcor 49..58, pycor 34..41` (80 m²); Door at `pxcor 51..52, pycor = 33`.
  - **Room N3 (`room-id = 3`):** `pxcor 60..70, pycor 28..37` (110 m²); Door at `pxcor 64..65, pycor = 27`.
  - **Room S1 (`room-id = 4`):** `pxcor 40..49, pycor 11..21` (110 m²); Door at `pxcor 41..42, pycor = 22`.
  - **Room S2 (`room-id = 5`):** `pxcor 51..57, pycor 8..15` (56 m²); Door at `pxcor 54..55, pycor = 16`.
  - **Room S3 (`room-id = 6`):** `pxcor 63..70, pycor 8..15` (64 m²); Door at `pxcor 64..65, pycor = 16`.

#### Quantitative Map Comparability Verification (Verified Computationally)
| Spatial Metric | Map A (Straight Corridor) | Map B (Crooked Corridor + Alcoves) | Controlled Difference |
|---|---:|---:|---|
| Outer Building Footprint | `62 m × 36 m` (`x=10..71, y=7..42`) | `62 m × 36 m` (`x=10..71, y=7..42`) | **Exact match** |
| Big Social Area (Walkable + Cover) | `716 m²` + `32 m²` cover | `716 m²` + `32 m²` cover | **Exact match** |
| Total Indoor Walkable Area | `1,502 m²` | `1,500 m²` | **0.13% difference** |
| Number of Exits / Exit Width | `4` exits / `10 m` total | `4` exits / `10 m` total | **Exact match (identical coords)** |
| Number of Classrooms / Doors | `6` rooms / `12` door patches | `6` rooms / `12` door patches | **Exact match** |
| Uniform Corridor Width | `4 m` | `4 m` | **Exact match** |
| Recessed Alcoves | `0` (`0 m²`) | `4` (`24 m²`) | **Experimental contrast** |
| Portal `(33,24)` → East Exit `(71,24)` BFS Path | `38 m` | `56 m` | Dog-leg elongation (`+18 m`) |
| Mean Indoor Distance to Nearest Exit | `18.54 m` | `20.48 m` | Comparable (`+1.94 m`) |
| Direct End-to-End Corridor Sightline | **Yes (100%)** | **No (0%, broken by 3 bends)** | **Experimental contrast** |
| Corridor+Alcove Pairwise LoS Visibility Ratio | **1.000** | **0.308** (`-69.2%`) | **Experimental contrast** |
| Unreachable Patches / Wall Leaks | `0` / `0` | `0` / `0` | **Verified connected & watertight** |

#### ASCII Floor-Plan Schematics (`x = 10..71`, `y = 42` down to `7`)
Legend: `#` Wall, ` ` Social Area, `C` Cover Island, `:` Corridor, `a` Alcove, `r` Classroom, `D` Lockable Door, `E` Exit.

```text
MAP A: Straight Corridor (use-crooked-corridor? = false)
42 ##########EE##################################################
41 #                      #######################################
37 #                      #rrrrrrrrrrr#rrrrrrrrrrrr#rrrrrrrrrrr##
34 #     CC        CC     #rrrrrrrrrrr#rrrrrrrrrrrr#rrrrrrrrrrr##
31 #          CC          #rrrrrrrrrrr#rrrrrrrrrrrr#rrrrrrrrrrr##
28 #          CC          #rrrrrrrrrrr#rrrrrrrrrrrr#rrrrrrrrrrr##
27 #                      #####DD##########DD##########DD########
26 E                      ::::::::::::::::::::::::::::::::::::::#
25 E                      ::::::::::::::::::::::::::::::::::::::E
24 E                      ::::::::::::::::::::::::::::::::::::::E
23 E                      ::::::::::::::::::::::::::::::::::::::#
22 #                      #####DD##########DD##########DD########
21 #          CC          #rrrrrrrrrrr#rrrrrrrrrrrr#rrrrrrrrrrr##
16 #     CC        CC     #rrrrrrrrrrr#rrrrrrrrrrrr#rrrrrrrrrrr##
13 #                      #rrrrrrrrrrr#rrrrrrrrrrrr#rrrrrrrrrrr##
 7 ##########EE##################################################

MAP B: Crooked Corridor with Alcoves (use-crooked-corridor? = true)
42 ##########EE##################################################
41 #                      #rrrrr##########rrrrrrrrrr#############
37 #                      #rrrrr##########rrrrrrrrrr#rrrrrrrrrrr#
34 #     CC        CC     #rrrrr######aaa#rrrrrrrrrr#rrrrrrrrrrr#
33 #     CC        CC     #rrrrr######aaa###DD#######rrrrrrrrrrr#
32 #                      #rrrrr#:::::::::::::::::###rrrrrrrrrrr#
31 #          CC          #rrrrrD:::::::::::::::::###rrrrrrrrrrr#
30 #          CC          #rrrrrD:::::::::::::::::###rrrrrrrrrrr#
29 #          CC          #rrrrr#:::::::::::::::::###rrrrrrrrrrr#
28 #          CC          #rrrrr#::::#########::::###rrrrrrrrrrr#
27 #                      #######::::#########::::#######DD######
26 E                      :::::::::::#########::::######::::::::#
25 E                      :::::::::::#######aa::::######::::::::E
24 E                      :::::::::::#######aa::::######::::::::E
23 E                      :::::::::::#######aa::::######::::::::#
22 #                      ##aaa###DD##########::::######::::#####
21 #          CC          ##aaa##rrrrrrrrrr###::::######::::#####
20 #          CC          #######rrrrrrrrrr###::::::::::::::#####
17 #                      #######rrrrrrrrrr###::::::::::::::#####
16 #     CC        CC     #######rrrrrrrrrr####DD###aaa##DD######
15 #     CC        CC     #######rrrrrrrrrr#rrrrrrr#aaa#rrrrrrrr#
11 #                      #######rrrrrrrrrr#rrrrrrr#####rrrrrrrr#
 8 #                      ##################rrrrrrr#####rrrrrrrr#
 7 ##########EE##################################################
```

---

## 3. Process Overview and Scheduling

The simulation runs in discrete 1-second ticks (`go` procedure). Within each tick, subsystems execute in the fixed **14-step deterministic phase order** below. Within any `ask <agentset>` step, NetLogo's built-in random shuffle executes agents asynchronously using the seeded PRNG (ensuring exact bitwise reproducibility under `use-fixed-seed? = true` in NetLogo 7.0.4).

| Step | Procedure Name | Acting Entities | Core Actions Executed Each Tick (`dt = 1 s`) |
|---|---|---|---|
| **1** | `update-crowd-and-bfs` | Patches | Update `local-crowd` on walkable patches; refresh `dist-perp-actual` BFS if perpetrator moved ≥ 2 m; refresh `dist-perp-intel` BFS if `intel-perp-patch` changed. |
| **2** | `spawn-bystanders` | Observer | With probability `bystander-arrival-rate` (if `bystanders-spawned < 30`), spawn a late-arriving student at an exterior edge walking toward Main Entrance `(10, 24)`. |
| **3** | `update-network-and-sos` | Observer | Decay/recompute `network-load` from active non-essential & 112 calls; process SOS Alarm PDV indexing, VMA timer (`+60 s`), and agency dispatch scheduling `[AUTH, p. 28–30 (PDF 16–18)]`. |
| **4** | `spawn-responders` | Observer | Spawn Police Wave 1, Police Wave 2, Fire/Rescue, and EMS Waves 1–2 when `ticks` reaches their scheduled arrival times; return ambulances from `ambulance-return-queue`. |
| **5** | `update-zones-and-command` | Observer & Patches | Update dynamic Hot/Warm/Cold patch `zone` states based on perpetrator status, `dist-perp-actual`, `police-cleared?`, and `auth-warm-zone-joint-extraction?` `[AUTH, p. 44–45 (PDF 32–33)]`; update windshield report, joint command, and medical direction flags. |
| **6** | `step-perpetrator` | `perpetrators` | Advance along approach/sweep path, detect visible targets or audible phone rings, breach locked doors if alerted by phone, fire firearm (or reload), and engage visible responders `[AUTH, p. 13–14, 37 (PDF 5–6, 25)]`. |
| **7** | `step-civilian-sensing` | `civilians` (alive) | Detect visual/auditory cues (gunshots, visible weapon, peer warnings, VMA, authority directives), decrement `reaction-delay`, place/retry 112 calls, handle non-essential calls, phone ring compromises, and rumor spread `[CIV, p. 1]`. |
| **8** | `step-civilian-actions` | `civilians` (alive, not carried) | Execute *Fly – Sök skydd – Larma* decision tree: flee (with/without crowd avoidance), shelter in alcove/cover/classroom (locking door), help nearby injured peers, comply with cordons/authority orders, or disperse once outdoors `[CIV, p. 1]`. |
| **9** | `step-police` | `police-units` (alive) | Perform standoff/windshield report, establish cordons/guards, advance in tactical pairs (`immediate entry` vs `freeze-the-scene`), identify civilians (`hands-empty?`), clear corridor/rooms (using blueprints/breaching if enabled), engage & neutralize perpetrator, and perform post-threat `<C>A` care `[AUTH, p. 20, 35–40 (PDF 10, 23–28)]`. |
| **10** | `step-fire` | `fire-units` (alive) | Establish exterior cordons & warn/evacuate civilians, share blueprints/breach locked doors for police, act as security lookout (`säkerhetsfunktion`), perform `<C>A` care, and extract casualties from Warm/Cold Zone to inner shelter or Outer CCP `[AUTH, p. 21, 36, 49 (PDF 11, 24, 37)]`. |
| **11** | `step-ems` | `ems-units` (alive) | Establish medical direction decision, perform physiological triage (`sållningstriage`), embed in Warm-Zone joint rescue teams, deliver `<C>A` & `<C>ABCDE` care at Outer CCP, and dispatch prioritized ambulances to hospital `[AUTH, p. 21, 48–51 (PDF 11, 36–39)]`. |
| **12** | `step-casualty-physiology` | `civilians` (`yellow`/`red`) | Decrement `survival-timer` by `deterioration-rate`; transition to `"deceased"` if `survival-timer <= 0` (unless already `in-hospital?`) `[AUTH, p. 48 (PDF 36)]`. |
| **13** | `update-visuals-and-metrics` | Observer | Update patch colors (zones) and turtle shapes/colors, increment counters, and advance NetLogo clock (`tick`). |
| **14** | `check-stop-condition` | Observer | Stop simulation if `ticks >= max-ticks` OR (`perpetrator-neutralized? = true` AND all living injured civilians are `in-hospital?` AND no alive non-sheltered civilian remains inside the building; once neutralized and all living casualties are in hospital, sheltered civilians are counted as safe and run terminates). |

---

## 4. Design Concepts

All 11 design concepts of Grimm et al. (2020) are addressed explicitly below.

### 4.1 Basic Principles
The model integrates four domain-grounded principles:
1. **Civilian Protective Action Theory (*Fly – Sök skydd – Larma*):** Civilians respond to armed violence via a prioritized hierarchy—immediate flight avoiding crowds, concealment/cover when egress is blocked, acoustic stealth (silencing phones), structured emergency alerting, and compliance with authorities `[CIV, p. 1]`.
2. **Swedish Multi-Agency PDV Crisis Management Doctrine (*Samverkan vid PDV*):** Emergency response spans Phases 1–5 (incoming 112 call/indexing → safe approach/windshield report → immediate life-saving violence interruption → collaboration/command → structured care chain *vårdkedjan*) guided by the twin heuristic questions *"What is most dangerous right now?"* (`Farligast just nu`) and *"What is most important right now?"* (`Viktigast just nu`) `[AUTH, p. 10 (PDF 3); p. 25, 27 (PDF 13, 15)]`.
3. **Dynamic Risk-Based Spatial Zoning (*Het / Varm / Kall zon* & *Tillräckligt säkert*):** Rescue and medical operations need not wait for total threat elimination when police clearing creates a *sufficiently safe* Warm Zone whose life-saving gains outweigh residual risk `[AUTH, p. 9–11 (PDF 2–4); p. 44–45, 48–49 (PDF 32–33, 36–37)]`.
4. **Architectural Space Syntax & Sightline Exposure:** Corridor linearity versus dog-leg bends with recessed alcoves governs line-of-sight exposure, crowd bottlenecks, hiding viability, and tactical clearing time `[AMBIGUITY-02]`.

### 4.2 Emergence
System-level outcomes emerge from local agent interactions, policy switch configurations, and corridor geometry rather than being hard-coded:
- **Total fatalities, preventable bleeding deaths, and survival ratios** emerge from the race between perpetrator firing rate, civilian escape/concealment, police neutralization speed, and medical `<C>A`/extraction/transport latency.
- **Exit bottlenecks and crowd crush delays** emerge in the Big Social Area and Main Entrance when `civ-know-emergency-exits?` or `civ-avoid-crowds?` is OFF.
- **Information cascades and network collapse** emerge when panicked civilians simultaneously generate non-essential calls (`civ-avoid-network-overload? = false`) or spread false sightings (`civ-no-unconfirmed-info? = false`), degrading SOS Alarm indexing and police interception.
- **Geometry-policy interaction effects** emerge when comparing Map A vs. Map B—for instance, `civ-silence-phones?` and `auth-relay-live-112-updates?` exhibit stronger marginal effects in the Crooked Corridor with Alcoves (Map B) where sightlines are short and hiding is frequent.

### 4.3 Adaptation
- **Civilians** adaptively switch between `fleeing`, `sheltering`, `hidden`, and `helping` based on real-time threat proximity, exit blockage, crowd density, peer warnings, VMA broadcasts, and authority instructions `[CIV, p. 1]`. Hidden civilians remain alert (`var uppmärksam på det du ser och hör` `[CIV, p. 1]`) and transition back to `fleeing` if the perpetrator moves far away and an exit route opens.
- **Police** dynamically re-route from systematic blind room/corridor sweeping to direct shortest-path interception whenever fresh live 112 sightings (`auth-relay-live-112-updates?`), witness relays, gunshots, or visual contact update `intel-perp-patch` `[AUTH, p. 15 (PDF 7); p. 38 (PDF 26)]`. Once the perpetrator is neutralized, Police adaptively shift roles to `<C>A` first aid and evacuation support `[AUTH, p. 20 (PDF 10); p. 40 (PDF 28)]`.
- **Fire/Rescue & EMS** dynamically advance into newly cleared Warm Zones and immediately retreat to safer cover (`retreating`) if perpetrator movement causes their current sector to revert from Warm to Hot Zone `[AUTH, p. 44 (PDF 32)]`.

### 4.4 Objectives
- **Civilians:** Maximize personal survival (leave the building safely or secure concealed cover), warn/help nearby civilians if enabled, and relay accurate intelligence to 112 `[CIV, p. 1]`.
- **Perpetrator:** Maximize casualties by pursuing visible groups/crowds (`riktat mot en grupp av människor` `[AUTH, p. 37 (PDF 25)]`) and investigating acoustic cues (phone rings), continuing until neutralized without seeking self-preservation `[AUTH, p. 5, 13, 37 (PDF 1, 5, 25)]`.
- **Police:** Primary objective is earliest possible interruption/neutralization of ongoing lethal violence (`avbryta det pågående dödliga våldet`); secondary objectives are protecting civilians/responders and supporting `<C>A` life-saving care `[AUTH, p. 20 (PDF 10); p. 38 (PDF 26)]`.
- **Fire/Rescue & EMS:** Minimize preventable deaths through rapid perimeter protection, Warm-Zone extraction, physiological triage prioritizing severe bleeding/airway injuries (`<C>A`), and rapid hospital transport `[AUTH, p. 21 (PDF 11); p. 47–51 (PDF 35–39)]`.

### 4.5 Learning
Agents do **not** perform reinforcement learning or cross-episode evolutionary learning during the acute 20-minute incident `[AMBIGUITY-01]`. However, agents exhibit **in-episode situational updating**: civilians acquire new exit knowledge (`known-exits`) via observation/warnings/orders, and authorities progressively build and refine their shared operational picture (`samlad lägesbild`, `intel-perp-patch`, `police-cleared?`) through 112 relays, windshield reports, and direct exploration `[AUTH, p. 29 (PDF 17); p. 46 (PDF 34)]`.

### 4.6 Prediction
- **Civilians** predict route safety heuristically by comparing `dist-perp-actual` (or distance to perceived threat) along candidate exit directions against current distance—avoiding exits that require running toward a known threat (`fleeing` → `sheltering` transition) `[CIV, p. 1]` `[AMBIGUITY-08]`.
- **Authorities** perform continuous short-horizon risk assessment (`kontinuerlig riskbedömning` `[AUTH, p. 16 (PDF 8); p. 44 (PDF 32)]`), predicting threat exposure via dynamic Hot/Warm/Cold zone boundaries and staging vehicles out of direct building sightlines to anticipate responder ambush `[AUTH, p. 32–33 (PDF 20–21)]`.

### 4.7 Sensing
- **Visual Sensing (`has-los?`):** All mobile agents use ray-casted line of sight (`0.25 m` step check blocked by `"wall"`, `"cover"`, and closed `"door"` patches) within `visual-range = 35 m` (indoors/outdoors) `[AMBIGUITY-37]`.
- **Auditory Sensing:**
  - Gunshots are audible across the entire building and up to `45 m` Euclidean distance (penetrating walls) `[AMBIGUITY-37]`.
  - Civilian verbal warnings and authority loudspeaker/verbal commands carry `8 m` (reduced to `4 m` across walls) `[AMBIGUITY-37]`.
  - Unsilenced mobile phone rings/vibrations carry `12 m` in open corridor/social area (`8 m` through 1 wall/door) and can be localized by the perpetrator `[CIV, p. 1]` `[AMBIGUITY-09]`.
  - Security lookout whistle (`visselpipa` `[AUTH, p. 36 (PDF 24)]`) carries `25 m` through noise, instantaneously triggering Warm-Zone team retreat if threat approaches.
- **Remote / Broadcast Sensing:** VMA/SMS alerts reach indoor/approaching civilians globally once broadcast (`p_receive_vma = 0.85` per civilian `[AMBIGUITY-23]`); Rakel/RAPS talkgroup shares `intel-perp-patch`, windshield report, and zone states among all connected authorities `[AUTH, p. 22, 32, 39 (PDF 12, 20, 27)]`.

### 4.8 Interaction
- **Perpetrator ↔ Civilians:** Direct lethal firearm engagement (line-of-sight ballistic hit checks) and acoustic detection of unsilenced phones.
- **Perpetrator ↔ Police/Responders:** Direct firefight upon mutual visual contact; perpetrator may also shoot exposed approaching responders if `auth-safe-approach-and-security? = false`.
- **Civilian ↔ Civilian:** Local crowd congestion impedance (`local-crowd`), verbal threat warning (`civ-warn-others?`), physical assistance for injured peers (`civ-help-others?`), rumor contagion (`civ-no-unconfirmed-info?`), and indirect competition for shared cellular `network-capacity` (`civ-avoid-network-overload?`).
- **Civilian ↔ Authorities:** 112 emergency calls to SOS Alarm (with structured vs vague content), visual hands-empty identification check by Police, verbal compliance with evacuation/shelter/cordon orders, and physical `<C>A` treatment, triage, extraction, and ambulance transport.
- **Authority ↔ Authority:** SOS Alarm dispatch & live 112 relay to Police; open Rakel windshield report & shared situational picture (`samlad lägesbild`); Fire/Rescue blueprint sharing & door breaching for Police; Police corridor clearing enabling Fire+EMS Warm-Zone joint extraction teams (`samarbetsgrupper`) `[AUTH, p. 22, 32, 38, 49 (PDF 12, 20, 26, 37)]`.

### 4.9 Stochasticity
Stochasticity is used strictly via NetLogo's built-in PRNG (governed by `random-seed`) to model unobservable human variability and physical uncertainty:
- Initial indoor civilian coordinates within architectural zones, individual `base-speed`, and late bystander arrival timing `[AMBIGUITY-04, AMBIGUITY-05, AMBIGUITY-30]`.
- Reaction delays (`civ-immediate-action? = false`), non-compliance draws, rumor generation, phone ring timing, and VMA receipt `[AMBIGUITY-06, AMBIGUITY-09, AMBIGUITY-13, AMBIGUITY-14, AMBIGUITY-23]`.
- Ballistic hit resolution (perpetrator & police), gunshot injury severity classification (`instant fatal` / `red` / `yellow`), and baseline physiological `survival-timer` draws `[AMBIGUITY-28, AMBIGUITY-31, AMBIGUITY-32]`.
- Asynchronous agent execution order inside `ask <agentset>` blocks.

### 4.10 Collectives
- **Police Tactical Pairs (`pair-id`):** Police operate in 2-officer pairs (`arbeta i par` `[AUTH, p. 35 (PDF 23)]`) when `auth-safe-approach-and-security? = true`, keeping within `≤ 4 m` cohesion distance so both officers engage the perpetrator together and suppress ambush vulnerability.
- **Joint Multi-Agency Extraction Teams (`samarbetsgrupper`):** When `auth-warm-zone-joint-extraction? = true`, Fire/Rescue personnel (2–3) and an embedded EMS medic (`1`) form a coordinated Warm-Zone team supported by Police corridor security or a dedicated Fire `lookout` (`säkerhetsfunktion`) `[AUTH, p. 36 (PDF 24); p. 49 (PDF 37)]`.
- **Classroom Shelter Groups:** Civilians sheltering inside a classroom share door-lock status (`door-locked?` on that classroom's `door` patches).

### 4.11 Observation
The following outputs are recorded continuously on the NetLogo Interface (Monitors & Plots) and exported at run end for BehaviorSpace statistical comparison across switch settings and maps:

| Output Metric (NetLogo Reporter) | Description |
|---|---|
| `count-deceased` | Total civilian fatalities (instant + bled out). |
| `count-preventable-deaths` | Civilian fatalities who initially survived gunshot (`red`/`yellow`) but died before reaching hospital (`survival-timer <= 0`). |
| `count-injured-survived` | Injured civilians (`red` + `yellow`) who reached hospital alive (`in-hospital? = true`). |
| `count-uninjured-evacuated` | Uninjured civilians safely evacuated or sheltered until all-clear. |
| `count-responder-casualties` | Police, Fire, or EMS personnel incapacitated (`health <= 0`). |
| `time-to-first-112` | `first-112-tick - attack-start-tick` (can be negative when `civ-report-suspicious-early? = true`!). |
| `time-to-neutralization` | `neutralized-tick - attack-start-tick` (seconds of active lethal violence). |
| `mean-time-to-ca` | Mean seconds from injury tick to `<C>A` hemorrhage/airway care across treated casualties. |
| `mean-time-to-hospital` | Mean seconds from injury tick to hospital ambulance departure across transported casualties. |
| `calls-112-drop-rate` | `calls-112-dropped / max(1, calls-112-connected + calls-112-dropped)`. |
| `phone-compromise-events` | Count of hiding civilians whose position was revealed to perpetrator by an unsilenced phone ring. |
| `bystanders-turned-away` | Count of approaching students saved from entering campus by perimeter cordons. |

**Interface Plots (4 Standard NetLogo Plots):**
1. **Civilian Status Over Time:** Uninjured Indoors, Sheltered/Hidden, Evacuated Safe, Injured (Red), Injured (Yellow), In Hospital, Deceased.
2. **Care-Chain Progress (`vårdkedjan`):** Untreated Injured, `<C>A` Treated, At Outer CCP, Transported to Hospital.
3. **Cellular Network Load vs. 112 Drops:** `network-load`, `network-capacity`, cumulative `calls-112-dropped`.
4. **Zone Dynamics:** Count of indoor patches in Hot Zone, Warm Zone, and Cold Zone over ticks.

---

## 5. Initialization

Executed by the `setup` procedure in the following strict deterministic order:

1. **Clear & Seed PRNG (NetLogo 7.0.4 Reproducibility):**
   ```netlogo
   clear-all
   ifelse use-fixed-seed? [
     set active-seed seed-value
   ] [
     set active-seed new-seed
   ]
   random-seed active-seed
   ```
2. **Initialize Globals:** Reset all incident flags to `false`, tick trackers to `-1`, counters to `0`, `network-capacity = 40`, `max-bystanders = 30`, `ambulances-available = 0` (`+2` added on EMS Wave 1 arrival and `+2` on EMS Wave 2 arrival, totaling `4` ambulances `[AMBIGUITY-27]`), `ambulance-return-queue = []`, `pending-112-relays = []`, `intel-perp-patch = nobody`, `last-bfs-intel-patch = nobody`, `last-bfs-perp-patch = nobody`.
3. **Construct University Map (Map A or Map B):**
   - Set all patches to `space-type = "outdoor"`, `is-indoor? = false`, `is-walkable? = true`, `zone = "cold"`, `room-id = 0`, `alcove-id = 0`, `exit-id = -1`, `door-locked? = false`, `door-breached? = false`, `police-cleared? = false`, `corridor-guarded? = false`, `cordoned? = false`, `local-crowd = 0`.
   - Build outer walls, Big Social Area, 6 cover islands, 4 exits, and Corridor Portal per **Section 2.5**.
   - If `use-crooked-corridor? = false`, carve **Map A** (straight corridor + 6 classrooms + 6 doors); else carve **Map B** (crooked corridor + 4 alcoves + 6 classrooms + 6 doors).
   - Set `exit-patches-list = (list (patches with [exit-id = 0]) (patches with [exit-id = 1]) (patches with [exit-id = 2]) (patches with [exit-id = 3]))`.
   - Set `ccp-patch = patch 4 14`, `command-patch = patch 4 14`, `staging-south-patch = patch 4 14`, `staging-north-patch = patch 4 34`, `staging-exposed-patch = patch 4 24`.
4. **Precompute Static BFS Navigation Fields:** Run 6 exact 4-neighbor BFS passes over `patches with [is-walkable?]` to populate `dist-exit-0`..`dist-exit-3` (seeded from items `0..3` of `exit-patches-list`), `dist-ccp` (seeded from `(patch-set ccp-patch)`), and `dist-shelter` (seeded from `patches with [space-type = "alcove" or space-type = "room" or (space-type = "social" and any? neighbors4 with [space-type = "cover"])]`) (Section 7.1).
5. **Spawn Initial Indoor Civilians (`num-civilians`, default `120` `[AMBIGUITY-04]`):**
   - **Controlled Comparable Distribution across Map A & Map B `[AMBIGUITY-04]`:**
     - **60% (`round(0.60 * num-civilians)`, default `72`)** placed randomly on `patches with [space-type = "social"]` (identical social area across both maps).
     - **15% (`round(0.15 * num-civilians)`, default `18`)** placed randomly on `patches with [space-type = "corridor" or space-type = "alcove"]`.
     - **25% (remainder, default `30`)** distributed evenly (`5` per room at default `120`) across the 6 classrooms (`room-id = 1..6`, on `space-type = "room"` patches).
   - Initialize civilian state variables: `civ-origin = "indoor"`, `health-state = "uninjured"`, `survival-timer = -1`, `deterioration-rate = 0`, `ca-treated? = false`, `full-abcde-treated? = false`, `triaged? = false`, `evacuated? = false`, `at-ccp? = false`, `in-hospital? = false`, `preventable-death? = false`, `injury-tick = -1`, `ca-tick = -1`, `hospital-tick = -1`, `aware? = false`, `aware-tick = -1`, `action-state = "normal"`, `chosen-exit = -1`, `called-112? = false`, `call-112-retry-timer = 0`, `making-nonessential-call? = false`, `nonessential-call-timer = 0`, `phone-silenced? = false`, `phone-ring-cooldown = 0`, `last-seen-perp-patch = nobody`, `last-seen-perp-tick = -999`, `rumor-perp-patch = nobody`, `police-verified? = false`, `helping-target = nobody`, `being-helped-by = nobody`, `carried-by = nobody`, `shelter-target-patch = nobody`, `base-speed = 2.6 + random-float 1.0`, `known-exits = ifelse-value civ-know-emergency-exits? [[0 1 2 3]] [[0]]`, `hands-empty? = ifelse-value civ-empty-hands-for-police? [true] [random-float 1.0 < 0.30]`, `reaction-delay = ifelse-value civ-immediate-action? [0] [5 + random 11]`. (Late-arriving bystanders spawned in Step 2 initialize identically except `civ-origin = "bystander"`.)
6. **Spawn Single Perpetrator (`count perpetrators = 1`):**
   - Spawn at `patch 4 24` (west exterior campus plaza, `6 m` outside Main Entrance `(10, 24)`) with `status = "approaching"`, `health = 100`, `ammo-in-mag = 30`, `mag-size = 30`, `reload-timer = 0`, `move-speed = 1.6`, `phase = "approach"`, `target-patch = patch 10 24`, `breach-timer = 0`, `breaching-door-patch = nobody`, `shots-this-tick = 0` `[AMBIGUITY-17, AMBIGUITY-32]`.
   - Assign ordered `sweep-waypoints` matching active map:
     - Social Area sweep (identical): `[patch 15 24, patch 18 35, patch 28 35, patch 28 14, patch 18 14, patch 33 24]`.
     - Map A corridor sweep: `[patch 42 24, patch 52 24, patch 62 24, patch 69 24]`.
     - Map B corridor sweep: `[patch 41 24, patch 41 30, patch 54 30, patch 54 18, patch 64 18, patch 64 24, patch 69 24]`.
   - *(Note: Police entry units receive identical Social Area + Corridor `search-waypoints` upon spawning, plus classroom doorway coordinates `[patch 38 27, patch 51 27, patch 63 27, patch 38 22, patch 51 22, patch 63 22]` in Map A, or `[patch 39 30, patch 51 33, patch 64 27, patch 41 22, patch 54 16, patch 64 16]` + alcove entries `[patch 36 22, patch 46 33, patch 52 24, patch 60 16]` in Map B.)*
7. **Initialize Dynamic Perpetrator BFS & Clock:** Compute initial `dist-perp-actual` from perpetrator's starting patch; execute `reset-ticks`.

---

## 6. Input Data

This model does **not** load any external time-series input files, GIS shapefiles, or empirical data tables during simulation execution `[AMBIGUITY-01]`. All architectural geometries (Map A and Map B), behavioral parameters, and stochastic arrival processes (`bystander-arrival-rate`) are generated internally from NetLogo interface controls and documented constants. This design ensures full standalone portability inside a single NetLogo 7.0.4 `.nlogox` file.

---

## 7. Submodels

All equations, decision thresholds, and algorithmic steps below are specified at implementation precision for direct translation into NetLogo 7.0.4 code.

---

### 7.1 Spatial Geometry, Line-of-Sight (`has-los?`), Hearing, and BFS Navigation Fields

#### A. Ray-Casted Line of Sight (`to-report has-los? [p1 p2]`) `[AMBIGUITY-37]`
1. Let `d = [distance p2] of p1`. If `d > 35.0`, report `false`. If `d <= 1.0`, report `true`.
2. Let `n-steps = ceiling (d / 0.25)`.
3. For `i = 1` to `n-steps - 1`:
   - `tx = ([pxcor] of p1) + (([pxcor] of p2 - [pxcor] of p1) * (i / n-steps))`
   - `ty = ([pycor] of p1) + (([pycor] of p2 - [pycor] of p1) * (i / n-steps))`
   - Let `tp = patch (round tx) (round ty)`.
   - If `tp != p1` and `tp != p2`:
     - If `[space-type] of tp = "wall"` or `[space-type] of tp = "cover"` or (`[space-type] of tp = "door"` and `[door-locked?] of tp = true`), report `false`.
4. Report `true`.

#### B. Acoustic Wall-Count Approximation (`to-report wall-count-between [p1 p2]`) `[AMBIGUITY-37]`
Steps along segment `p1 → p2` at `0.5 m` increments and counts contiguous transitions into `"wall"` or locked `"door"` patches (`0`, `1`, `>= 2`).
- **Gunshot audible?** `distance <= 45` (or both patches `is-indoor? = true`).
- **Verbal warning / authority order audible?** `(wall-count = 0 and distance <= 8)` or `(wall-count = 1 and distance <= 4)`.
- **Unsilenced phone ring audible to perpetrator?** `(wall-count = 0 and distance <= 12)` or `(wall-count = 1 and distance <= 8)` `[AMBIGUITY-09]`.
- **Lookout whistle (`visselpipa`) audible?** `distance <= 25` `[AUTH, p. 36 (PDF 24)]` `[AMBIGUITY-37]`.

#### C. Breadth-First Search Distance Field (`to compute-bfs [seed-patches field-name]`) `[AMBIGUITY-38]`
Standard 4-neighbor (von Neumann `neighbors4`) BFS over `patches with [is-walkable?]` (treating `door-locked? = true` as passable for `dist-exit-*` and `dist-perp-intel` planning so pathing never disconnects classrooms, while movement checks handle locked doors explicitly):
1. Set `field = 9999` on all patches.
2. For each `p` in `seed-patches`: set `field = 0` on `p`, append `p` to FIFO `queue`.
3. While `not empty? queue`:
   - Pop `cur = first queue`, `queue = but-first queue`.
   - For each `nb` in `[neighbors4 with [is-walkable?]] of cur`:
     - If `[field] of nb > ([field] of cur + 1)`: set `[field] of nb = ([field] of cur + 1)`, append `nb` to `queue`.

#### D. NetLogo 7.0.4 Helper Reporters Required for Direct Translation
- **Numeric Clamping (`clamp` is not a built-in NetLogo primitive):**
  ```netlogo
  to-report clamp [x lo hi]
    report min (list hi (max (list lo x)))
  end
  ```
- **Exit Distance Lookup by ID (`0..3`):**
  ```netlogo
  to-report dist-to-exit-id [eid]
    if eid = 0 [ report dist-exit-0 ]
    if eid = 1 [ report dist-exit-1 ]
    if eid = 2 [ report dist-exit-2 ]
    report dist-exit-3
  end
  ```

---

### 7.2 Corner-Safe Movement and Crowd Congestion Mechanics `[AMBIGUITY-30]`

To prevent turtles from clipping diagonally across solid wall corners or passing through locked doors:
1. **Effective Speed Calculation:**
   - Base desired speed `v_base` (in m/tick):
     - Civilian running (`fleeing` / `sheltering`): `base-speed` (`2.6–3.6 m/s`); walking (`normal` / `bystander`): `0.45 * base-speed`.
     - Civilian injured `yellow`: multiplied by `0.45` (or `0.75` if `being-helped-by != nobody` `[AMBIGUITY-11]`).
     - Civilian helping a `yellow` peer: capped at peer's boosted speed (`0.75 * peer-base-speed`).
     - Civilian injured `red`: `0.0` (non-ambulatory unless carried/dragged).
   - **Crowd Congestion Factor:** `crowd_factor = max(0.35, 1.0 - 0.08 * max(0, [local-crowd] of patch-here - 2))` `[AMBIGUITY-30]`.
   - Effective step distance per tick: `v_eff = v_base * crowd_factor`.
2. **Corner-Safe Step Execution (`to move-toward-patch [target-p step-dist can-pass-locked?]`):**
   - Divide `step-dist` into `k = ceiling (step-dist / 0.5)` sub-steps of length `ds = step-dist / k`.
   - For each sub-step:
     - Determine next candidate neighbor `next-p` toward `target-p` (using BFS downhill gradient when moving via distance field, or direct heading when `has-los? patch-here target-p`).
     - Face `next-p` (adding tiny jitter `random-float 10 - 5` deg only if multiple equally good patches exist).
     - Compute candidate coordinates `(nx, ny)` at distance `ds` along heading. Let `cand-p = patch (round nx) (round ny)`.
     - Allow move ONLY if `[is-walkable?] of cand-p = true` AND (`can-pass-locked?` OR NOT `[door-locked?] of cand-p`) AND (if diagonal move from `(pxcor, pycor)` to `(pxcor±1, pycor±1)`, BOTH orthogonal intermediate patches `(pxcor±1, pycor)` and `(pxcor, pycor±1)` are walkable).
     - If blocked, select best passable neighbor in `neighbors4` minimizing distance to `target-p` and step `ds` toward its center.

---

### 7.3 Civilian Perception, Reaction Delay, Early Reporting, and Rumor Propagation

Each tick, every alive civilian executes:
1. **Threat Perception (triggers `aware? = true`, `aware-tick = ticks` if not yet aware):**
   - **Direct Visual Detection of Weapon/Perpetrator:** If `perpetrator` is alive and `has-los? patch-here ([patch-here] of perp)`:
     - Update `last-seen-perp-patch = [patch-here] of perp`, `last-seen-perp-tick = ticks`.
     - If `[status] of perp = "approaching"` (before first shot):
       - If `civ-report-suspicious-early? = true`: become `aware? = true` and immediately attempt a structured 112 call (`pre-shot alarm`) `[CIV, p. 1]` `[AMBIGUITY-17]`.
     - Else (`[status] of perp = "active"` or `"reloading"`): become `aware? = true`.
   - **Auditory Gunshot Detection:** If `attack-started? = true` and perpetrator fired this tick (or `ticks - attack-start-tick <= 3`) and gunshot is audible (Section 7.1B): become `aware? = true`.
   - **Peer Warning (`civ-warn-others? = true`):** Every aware, non-hidden civilian (`action-state = "fleeing"` or `"sheltering"`) broadcasts warning to unaware civilians within verbal hearing distance; recipients become `aware? = true` and inherit union of `known-exits` if `civ-know-emergency-exits? = false` `[CIV, p. 1]` `[AMBIGUITY-16]`.
   - **VMA/SMS Broadcast (`auth-cordon-and-vma-warning? = true`):** On `ticks = vma-sent-tick`, each unaware civilian becomes `aware? = true` with probability `0.85` `[AUTH, p. 39 (PDF 27)]` `[AMBIGUITY-23]`.
   - **Authority Verbal Orders:** Police or Fire within verbal hearing range alert unaware civilians (`aware? = true`) and share nearest safe exit ID `[AUTH, p. 21, 35 (PDF 11, 23)]`.
2. **Reaction Delay Countdown:** If `aware? = true` and `reaction-delay > 0`: decrement `reaction-delay` by `1` and take no movement action this tick (`civ-immediate-action? = true` sets `reaction-delay = 0` at initialization) `[CIV, p. 1]` `[AMBIGUITY-06]`.
3. **Visible Exit Discovery (when `civ-know-emergency-exits? = false`):** If any exit patch `e` has `distance <= 10` and `has-los? patch-here e`, add `[exit-id] of e` to `known-exits` `[AMBIGUITY-16]`.
4. **Rumor Generation & Spread (`civ-no-unconfirmed-info? = false`):**
   - Each aware civilian without a recent visual sighting (`ticks - last-seen-perp-tick > 10`) has a `p_rumor = 0.015/tick` chance of adopting a false/stale sighting `rumor-perp-patch` (a random indoor corridor/social patch `≥ 15 m` from actual perpetrator) and spreading it to peers within `8 m` (`p_adopt = 0.50`) or reporting it if calling 112 `[CIV, p. 1]` `[AMBIGUITY-14]`.
   - When `civ-no-unconfirmed-info? = true`, `rumor-perp-patch` always remains `nobody`.
5. **Unsilenced Phone Compromise (`civ-silence-phones? = false`):**
   - For each civilian in `action-state = "hidden"`:
     - If `civ-silence-phones? = true`, `phone-silenced? = true` (zero ring risk) `[CIV, p. 1]`.
     - If `civ-silence-phones? = false`, `phone-silenced? = false`. Each tick with probability `p_ring = 0.025` (if `phone-ring-cooldown <= 0`), an incoming call from outside/panicked peers makes the phone ring/vibrate (setting `phone-ring-cooldown = 30`). If audible to the perpetrator (Section 7.1B), increment `phone-compromise-events` and set perpetrator's acoustic alert target to this civilian's patch `[CIV, p. 1]` `[AMBIGUITY-09]`.

---

### 7.4 Civilian Tactical Decision Hierarchy (*Fly – Sök skydd – Larma*)

For each alive civilian with `aware? = true`, `reaction-delay = 0`, `carried-by = nobody`, and `health-state != "red"`:

1. **Outdoor Post-Evacuation Behavior (`not [is-indoor?] of patch-here` and `civ-origin = "indoor"`):**
   - Once outside the building (`evacuated?` becomes `true` when distance from nearest exit ≥ `3 m`):
     - If `civ-avoid-crowds? = true`: keep moving away from building exits until distance to all exits ≥ `12 m` and `local-crowd <= 3`, then remain safe (`action-state = "evacuated"`) `[CIV, p. 1]` `[AMBIGUITY-07]`.
     - If `civ-avoid-crowds? = false`: stop at `2–5 m` outside exit (`action-state = "evacuated"`), creating exterior exit congestion `[AMBIGUITY-07]`.
   - If `health-state = "yellow"` and outdoors: move directly toward `ccp-patch` (`dist-ccp`) for medical care.

2. **Late-Arriving Bystanders (`civ-origin = "bystander"`):**
   - Walk toward Main Entrance `(10, 24)` while unaware.
   - If encountering a cordoned patch (`[cordoned?] of patch-here` or Police/Fire cordon within `6 m`) or receiving VMA/gunshot cue:
     - Comply (turn away to world edge, `action-state = "turned-away"`, increment `bystanders-turned-away`) with probability `p_comply = 0.95` if `civ-follow-authority-orders? = true`, else `0.35` `[CIV, p. 1]` `[AUTH, p. 39 (PDF 27)]` `[AMBIGUITY-13]`.
     - If non-compliant or no cordon exists (`auth-cordon-and-vma-warning? = false`), continue toward Main Entrance until directly hearing gunshots/seeing threat, at which point transition to standard fleeing behavior.

3. **Indoor Protective Decision (`[is-indoor?] of patch-here`):**
   - **Check Authority Override Orders:** If a Police or Fire unit within verbal range issues an explicit evacuation (`utrymning`) or shelter-in-place (`inrymning`) directive, comply with probability `0.95` (`civ-follow-authority-orders? = true`) vs `0.35` (`false`) `[CIV, p. 1]` `[AUTH, p. 25, 35 (PDF 13, 23)]` `[AMBIGUITY-13]`.
   - **Step A — Evaluate Reachable Safe Exits (if `civ-flee? = true`):**
     - Define perceived threat patch `T_perc`: use `last-seen-perp-patch` if `ticks - last-seen-perp-tick <= 15`, else `rumor-perp-patch` if non-`nobody`, else `nobody` (if gunshot heard without visual, approximate threat direction only if `dist-perp-actual <= 18`).
     - For each exit `e` in `known-exits`, compute exit utility cost:
       $$\text{Cost}(e) = d_{\text{exit}}(e) + w_{\text{crowd}} \cdot C(e) + w_{\text{threat}} \cdot R(e)$$
       where:
       - $d_{\text{exit}}(e)$ is the patch's BFS distance `dist-exit-e`.
       - $C(e)$ is the count of alive civilians within `4 m` of exit `e`; $w_{\text{crowd}} = 1.5$ if `civ-avoid-crowds? = true`, else `0.0` `[CIV, p. 1]` `[AMBIGUITY-07]`.
       - $R(e)$ is threat-blockage penalty: if `T_perc != nobody` and moving along `dist-exit-e` decreases distance to `T_perc` while `distance T_perc < 20 m`, or if perpetrator stands closer to exit `e` than the civilian (`[dist-exit-e] of T_perc < d_exit(e) + 2` and `[distance T_perc] < 25`), mark exit `e` as **blocked** (`R(e) = +1000`); otherwise `R(e) = 0` `[AMBIGUITY-08]`.
     - Select `e* = argmin Cost(e)`. Exit `e*` is **safely fleeable** iff `Cost(e*) < 500`.
   - **Step B — Action Selection:**
     - **Case 1 (Flee):** If `civ-flee? = true` AND `e*` is safely fleeable:
       - **Optional Peer Helping (`civ-help-others? = true`):** If `health-state = "uninjured"` and `helping-target = nobody` and NOT in perpetrator LoS (`not has-los? patch-here perp-patch`):
         - Look for nearest `yellow` injured civilian within `4 m` with `being-helped-by = nobody`; if found, link `helping-target` ↔ `being-helped-by` (`action-state = "helping"`) and escort them along `dist-exit-e*` `[CIV, p. 1]` `[AMBIGUITY-11]`.
         - Else if a `red` injured civilian with `being-helped-by = nobody` is within `3 m` and a cover/alcove patch is within `5 m`, drag them (`1.2 m/s`) behind cover/alcove, then resume fleeing `[AMBIGUITY-11]`.
       - Move toward exit `e*` via `dist-exit-e*` gradient, adding local neighbor crowd penalty `+ 0.6 * local-crowd` if `civ-avoid-crowds? = true` (Section 7.2).
     - **Case 2 (Seek Shelter / Hide):** Else if `civ-seek-shelter? = true` (either `civ-flee? = false`, or all known exits are blocked by perpetrator):
       - Select nearest unobstructed shelter patch (`space-type = "alcove"`, interior `"room"` patch with unlocked door, or walkable patch adjacent to `"cover"` breaking LoS to `T_perc`) `[CIV, p. 1]` `[AMBIGUITY-08]`.
       - Move toward `shelter-target-patch` (`action-state = "sheltering"`).
       - Upon arrival in `"alcove"`, `"room"`, or LoS-shielded cover patch: transition to `action-state = "hidden"`.
       - **Classroom Door Locking:** If inside a classroom (`room-id > 0`) and no fleeing civilian is currently inside its doorway, set `door-locked? = true` on that room's `door` patches (unless `door-breached? = true`) `[AMBIGUITY-08]`.
       - **Continuous Alertness While Hidden (`var uppmärksam` `[CIV, p. 1]`):** Every `5` ticks while `hidden`, if `civ-flee? = true` and `not has-los? patch-here perp-patch` and `[dist-perp-actual] of patch-here > 22` and a known exit is now unblocked, unlock door (if inside room) and transition to `fleeing` `[AMBIGUITY-08]`.
       - **Post-Neutralization Unlock:** When `perpetrator-neutralized? = true` and a Police/Fire unit reaches within `4 m` of a locked classroom door, unlock door immediately with probability `0.95` (`civ-follow-authority-orders? = true`) or `0.35` per check (`false`) `[CIV, p. 1]` `[AMBIGUITY-13]`.
     - **Case 3 (Fallback if both `civ-flee? = false` and `civ-seek-shelter? = false`):**
       - Civilian freezes/mills locally (takes random `0.5 m` jitter step away from perpetrator if in LoS; otherwise stays in place) `[AMBIGUITY-08]`.

---

### 7.5 Cellular Network Congestion, 112 Alarming, SOS Alarm Indexing, and Live 112 Relay

#### A. Cellular Network Load (`civ-avoid-network-overload?`) `[CIV, p. 1]` `[AMBIGUITY-12]`
- When `civ-avoid-network-overload? = false`: each aware civilian (indoors or recently evacuated) who is not currently on a call initiates a non-essential personal call with probability `0.06/tick`, lasting `45` ticks (`making-nonessential-call? = true`).
- When `civ-avoid-network-overload? = true`: zero non-essential calls are placed.
- Each tick, `network-load = (count civilians with [making-nonessential-call?]) + active-112-calls`.
- **112 Call Connection Probability:**
  $$p_{\text{connect}} = \begin{cases} 1.0 & \text{if } \text{network-load} \le \text{network-capacity} \ (40) \\ \max\!\left(0.15,\; 1.0 - 0.025 \cdot (\text{network-load} - 40)\right) & \text{if } \text{network-load} > 40 \end{cases}$$
  (Bounded below at `0.15` so network overload severely delays/drops calls without causing permanent deadlock `[AMBIGUITY-12]`.)

#### B. Civilian 112 Call Initiation (`civ-structured-112-alarm?`) `[CIV, p. 1]` `[AMBIGUITY-10]`
- Eligible callers: aware, alive civilians who are `hidden`, `evacuated`, or `fleeing` (out of immediate LoS), plus `pre-shot` spotters when `civ-report-suspicious-early? = true`.
- **Call Attempt Probability per Tick (if `not called-112?` and `call-112-retry-timer <= 0`):**
  - `civ-structured-112-alarm? = true`: `p_attempt = 0.25/tick` (or `1.0` immediately for pre-shot early weapon report). Call payload is **structured** (`has-weapon-info = true`, `has-exact-patch = (last-seen-perp-patch != nobody)`).
  - `civ-structured-112-alarm? = false`: `p_attempt = 0.08/tick`. Call payload is **vague** (`has-weapon-info = false`, `has-exact-patch = false`, only university building location).
- **Live Follow-Up Sightings (`auth-relay-live-112-updates?`):** Any civilian who observes the perpetrator at a new location `>= 8 m` from their previous report can place a follow-up 112 update (`cooldown = 20 s`) subject to `p_connect`.
- **Call Resolution:** Draw `u ~ Uniform(0,1)`.
  - If `u <= p_connect`: call connects (`calls-112-connected += 1`, `active-112-calls += 1`, `called-112? = true`, `first-112-tick = ticks` if `-1`; increment `structured-112-count` if structured payload else `vague-112-count`).
  - Else: call drops (`calls-112-dropped += 1`, `call-112-retry-timer = 10` ticks).

#### C. SOS Alarm Indexing & Agency Dispatch (`auth-prio-dispatch-all-agencies?`) `[AUTH, p. 22, 28–30 (PDF 12, 16–18)]` `[AMBIGUITY-18]`
- **When `auth-prio-dispatch-all-agencies? = true`:**
  - When `structured-112-count >= 1` OR `vague-112-count >= 2` (and `pdv-confirmed-tick = -1`), SOS Alarm immediately confirms PDV (`pdv-confirmed-tick = ticks`) via external police listening / *prio-prio-linjen* and simultaneous multi-agency *medlyssning*:
    - `police-dispatch-tick = ticks + 10` (call triage & *prio-prio* transfer)
    - `fire-dispatch-tick = ticks + 15`
    - `ems-dispatch-tick = ticks + 15`
- **When `auth-prio-dispatch-all-agencies? = false`:**
  - On first connected call (`calls-112-connected >= 1` and `police-dispatch-tick = -1`), incident is initially mis-indexed as a routine assault/accident (`normalinsats`), unless `structured-112-count >= 4`:
    - `police-dispatch-tick = ticks + 55` (`+45 s` mis-indexing delay `[AMBIGUITY-18]`)
    - `ems-dispatch-tick = ticks + 55`
    - `fire-dispatch-tick` is **NOT scheduled** until either `structured-112-count >= 4` OR the first arriving Police/EMS unit visually confirms PDV on scene (`pdv-confirmed-tick = ticks`, `fire-dispatch-tick = ticks + 15`; directly reproducing the Kronan Trollhättan delayed Fire/Rescue alerting pattern `[AUTH, p. 30 (PDF 18)]`).

#### D. Responder Driving Travel Times & Wave Arrivals `[AMBIGUITY-34, AMBIGUITY-35, AMBIGUITY-36]`
Once `*-dispatch-tick` is set, units arrive at the campus perimeter after fixed deterministic driving times (baseline comparable across runs):
- **Police Wave 1 (`2` officers, Pair 1):** `police-dispatch-tick + 120` s (`2 min` travel).
- **Police Wave 2 (`4` officers, Pairs 2–3):** `police-dispatch-tick + 270` s (`4.5 min` travel).
- **Fire/Rescue Crew (`5` firefighters):** `fire-dispatch-tick + 180` s (`3 min` travel).
- **EMS Wave 1 (`4` paramedics + `2` ambulances):** `ems-dispatch-tick + 180` s (`3 min` travel).
- **EMS Wave 2 (`4` paramedics + `2` ambulances):** `ems-dispatch-tick + 330` s (`5.5 min` travel).

#### E. Live 112 Intelligence Relay (`auth-relay-live-112-updates?`) `[AUTH, p. 15 (PDF 7)]` `[AMBIGUITY-19]`
- When `auth-relay-live-112-updates? = true`: every connected structured 112 call carrying a sighting (`last-seen-perp-patch` or, if `civ-no-unconfirmed-info? = false`, a `rumor-perp-patch` with `rumor-calls-112 += 1`) appends `[ticks + 5, sighted-patch, is-rumor?]` to `pending-112-relays`; in Step 3 each tick, entries with `delivery-tick <= ticks` are popped and update `intel-perp-patch`, `intel-perp-tick = ticks`, `intel-is-rumor?` (unless an officer on scene has direct visual contact within the last `5 s`, which takes priority over 112/rumors).
- When `auth-relay-live-112-updates? = false`: `intel-perp-patch` is initialized only to Main Entrance `(10, 24)` upon dispatch and is updated solely by direct Police/Fire/EMS visual sightings or indoor gunshot triangulation (`± 6 m` noise).

---

### 7.6 Perpetrator Behavior, Target Selection, Ballistics, and Reloading `[AUTH, p. 13–14, 37, 66 (PDF 5–6, 25, 42)]`

Executed each tick while `status != "neutralized"`:
1. **Reloading (`status = "reloading"`):** Decrement `reload-timer` by `1`. When `reload-timer = 0`, set `ammo-in-mag = mag-size (30)`, `status = "active"`. Do not move or shoot while reloading `[AMBIGUITY-32]`.
2. **Pre-Attack Approach (`status = "approaching"`):**
   - Walk from `(4, 24)` toward Main Entrance `(10, 24)` at `1.4 m/s`.
   - Upon reaching `distance (patch 10 24) <= 1.0` (or if engaged by an early responder), set `status = "active"`, `attack-started? = true`, `attack-start-tick = ticks`, `phase = "social-sweep"`.
3. **Active Shooting & Target Selection (`status = "active"`):**
   - **Priority 1 — Armed Responders in LoS:** Identify all alive `police-units` (and exposed `fire-units`/`ems-units` within `25 m`) with `has-los? patch-here ([patch-here] of u)`. Perpetrator confronts police rather than retreating `[AUTH, p. 13, 37 (PDF 5, 25)]`.
   - **Priority 2 — Alive Civilians in LoS:** Identify all alive civilians (`uninjured`, `yellow`, `red` not yet deceased, prioritizing standing/uninjured groups `[AUTH, p. 37 (PDF 25)]`) within `visual-range = 35 m` with `has-los? patch-here ([patch-here] of c)`. Prefer the target with highest local civilian density (`[local-crowd] of [patch-here] of c`), tie-breaking by shortest distance.
   - **Firing Resolution (up to `2` aimed shots per tick `[AMBIGUITY-32]`):**
     - For each shot while `ammo-in-mag > 0` and a valid LoS target `tgt` exists:
       - Decrement `ammo-in-mag` by `1`, increment `total-shots-fired` by `1`, `shots-this-tick += 1`.
       - Compute per-shot hit probability as a function of distance `d = distance tgt` and target posture `[AMBIGUITY-32]`:
         $$p_{\text{hit}}(d) = \text{clamp}\!\left(0.75 \cdot e^{-0.045 \cdot d} \cdot m_{\text{posture}},\; 0.05,\; 0.85\right)$$
         where `m_posture = 1.0` (standing/normal/freezing), `0.70` (fleeing at running speed), `0.35` (partially covered/sheltering behind cover or alcove edge), `0.55` (tactical police pair using cover; `0.85` if exposed responder with `auth-safe-approach-and-security? = false`) `[AMBIGUITY-32]`.
       - If `random-float 1.0 < p_hit`:
         - If `tgt` is a civilian: apply gunshot wound (Section 7.7).
         - If `tgt` is a responder: subtract `35` health; if `health <= 0`, set `status = "incapacitated"`, increment `responder-casualties += 1`, and if carrying a casualty release them safely onto `patch-here` (`set carried-by nobody`, `set action-state "waiting-rescue"`) `[AMBIGUITY-31]`.
       - If `ammo-in-mag = 0`: set `status = "reloading"`, `reload-timer = 4`, stop firing.
4. **Movement & Hunting (if `status = "active"` and `shots-this-tick < 2`):**
   - If currently breaching a locked classroom door (`breaching-door-patch != nobody`, triggered only when hearing an unsilenced phone inside `[AMBIGUITY-33]`): decrement `breach-timer`; when `0`, set `door-locked? = false`, `door-breached? = true` on that room's doors and enter room.
   - Else if alerted by an audible phone ring (`phase = "investigate-sound"`): move toward `target-patch` along shortest indoor path (`move-speed = 1.6 m/s`). If blocked by a locked classroom door adjacent to the sound, initiate breach (`breach-timer = 15 s`). Once arriving within `2 m` with no visible targets, resume sweep waypoints.
   - Else if visible civilian target exists beyond `8 m` (not firing full burst): advance toward visible target cluster.
   - Else: follow ordered `sweep-waypoints` (`social-sweep` → `corridor-sweep`), checking unlocked classrooms (`distance <= 3 m` to unlocked door) and sweeping back from East Exit `(69, 24)` toward Social Area if all waypoints are completed while still active.

---

### 7.7 Casualty Trauma Physiology and Survival Outcomes `[AUTH, p. 5, 48, 50–51 (PDF 1, 36, 38–39)]`

1. **Upon Civilian Gunshot Hit:**
   - If civilian is already `"red"` or `"yellow"` and struck again: transition immediately to `"deceased"`.
   - If civilian was `"uninjured"`, draw `r ~ Uniform(0, 1)` `[AMBIGUITY-28]`:
     - `r < 0.25`: **Instant Fatal** → `health-state = "deceased"`, `injury-tick = ticks`, `survival-timer = 0`, `preventable-death? = false`, `action-state = "deceased"`.
     - `0.25 <= r < 0.70` (45% — reflecting high torso/vascular trauma share in civilian PDV shootings `[AUTH, p. 48 (PDF 36)]`): **Severe / Red** → `health-state = "red"`, `injury-tick = ticks`, `survival-timer = clamp (random-normal 420 90) 180 720` seconds, `deterioration-rate = 1.0`, `action-state = "waiting-rescue"`.
     - `r >= 0.70` (30%): **Moderate / Yellow** → `health-state = "yellow"`, `injury-tick = ticks`, `survival-timer = clamp (random-normal 900 180) 480 1500` seconds, `deterioration-rate = 0.6` (bleeds slower), `action-state = "fleeing"` (ambulatory at `0.45×` speed).
2. **Effects of Medical Interventions `[AUTH, p. 25, 50–51 (PDF 13, 38–39)]` `[AMBIGUITY-29]`:**
   - **Rapid `<C>A` Care (catastrophic hemorrhage control + airway, `15 s` by EMS, Fire, or Police):** sets `ca-treated? = true`, `ca-tick = ticks`, increments `casualties-treated-ca`; reduces `deterioration-rate` to `0.30/tick` (Red) or `0.10/tick` (Yellow).
   - **Full `<C>ABCDE` Stabilization at Outer CCP (`30 s` by EMS):** sets `full-abcde-treated? = true`; reduces `deterioration-rate` to `0.15/tick` (Red) or `0.05/tick` (Yellow).
   - **Hospital Transport (`in-hospital? = true`):** sets `hospital-tick = ticks`, stops deterioration (`deterioration-rate = 0`); casualty counts as survived (`count-injured-survived`) `[AUTH, p. 51 (PDF 39)]`.
3. **Per-Tick Deterioration:** Every alive `"red"` or `"yellow"` civilian with `not in-hospital?` subtracts `deterioration-rate` from `survival-timer`. If `survival-timer <= 0`, transitions to `health-state = "deceased"`, `action-state = "deceased"`, `preventable-death? = true` (counted in `count-preventable-deaths`).

---

### 7.8 Authority Safe Approach, Windshield Report, Rakel Shared Picture, and Dynamic Zoning

1. **Staging Coordinate Selection (`auth-safe-approach-and-security?`):**
   - `true`: Units spawn at `(0, 14)` and stage at `staging-south-patch (4, 14)` (or `staging-north-patch (4, 34)` for North cordon), completely shielded from Main Entrance LoS `[AUTH, p. 33 (PDF 21)]`.
   - `false`: Units spawn at `(0, 24)` and approach directly into `staging-exposed-patch (4, 24)` in direct LoS of Main Entrance `(10, 23..26)`, exposing arriving personnel if perpetrator is near the entrance `[AUTH, p. 32–33 (PDF 20–21)]` `[AMBIGUITY-21]`.
2. **Windshield Report & Rakel Collaboration (`auth-windshield-and-rakel?`):**
   - Record `first-arrival-tick` when the first responder of any agency arrives, and `two-agencies-arrived-tick` when at least two agencies have arrived on scene.
   - `true`: when `ticks >= first-arrival-tick + 5`, set `windshield-report-sent? = true`, `windshield-report-tick = ticks`. Joint command (`joint-command-established? = true`) activates at `two-agencies-arrived-tick + 15`; `fire-blueprints-shared?` becomes `true` immediately upon Fire arrival (if `auth-fire-facilitate-police? = true`), synchronizing `intel-perp-patch` and `zone` states `[AUTH, p. 32, 42, 46 (PDF 20, 30, 34)]`.
   - `false`: No open Rakel windshield broadcast; joint command, inter-agency intel sharing, and `fire-blueprints-shared?` are delayed until `two-agencies-arrived-tick + 60` `[AMBIGUITY-20]`.
3. **Dynamic Hot / Warm / Cold Zoning (`update-zones-and-command`) `[AUTH, p. 9–11 (PDF 2–4); p. 44–45 (PDF 32–33)]` `[AMBIGUITY-25]`:**
   - **If `perpetrator-neutralized? = true`:**
     - Once all indoor sectors are swept (or `20 s` after neutralization with police inside), **all patches become `"cold"`** (no Hot Zone needed once no active perpetrator remains `[AUTH, p. 45 (PDF 33)]`).
   - **If `perpetrator-neutralized? = false`:**
     - **Outdoor patches:** `"cold"` if `distance (patch 10 24) > 8` and `not has-los? self ([patch-here] of perp)`; outdoor patches in LoS of an active perpetrator within `25 m` are `"hot"`.
     - **Indoor patches when `auth-warm-zone-joint-extraction? = true`:**
       - `zone = "hot"` if `dist-perp-actual <= 14` OR `has-los? self ([patch-here] of perp)` OR `not police-cleared?`.
       - `zone = "warm"` (`tillräckligt säkert`) if `police-cleared? = true` AND `dist-perp-actual > 14` AND `not has-los? self ([patch-here] of perp)` AND (`corridor-guarded? = true` OR a Fire `lookout` is active with the extraction team) `[AUTH, p. 44–45, 49 (PDF 32–33, 37)]`.
       - **Dynamic Reversion:** If the perpetrator doubles back such that `dist-perp-actual <= 14` or regains LoS, affected patches immediately revert from `"warm"` to `"hot"` (and `police-cleared?` resets to `false`), prompting Warm-Zone rescue teams to retreat `[AUTH, p. 44 (PDF 32)]`.
     - **Indoor patches when `auth-warm-zone-joint-extraction? = false`:**
       - All indoor patches remain `"hot"` until `perpetrator-neutralized? = true` (forcing Fire/EMS to wait outside in Cold Zone).

---

### 7.9 Police Tactical Response `[AUTH, p. 20, 35–40, 49 (PDF 10, 23–28, 37)]`

1. **Wave Roles & Entry Timing (`auth-immediate-police-entry?`):**
   - **Wave 1 (`2` officers, Pair 1):** Assigned `role = "entry"`.
     - If `auth-immediate-police-entry? = true`: `prep-timer = 10 s` (standoff check + gear), then immediately enter via Main Entrance `(10, 24)` (`självständigt agerande`) `[AUTH, p. 32, 35, 38 (PDF 20, 23, 26)]`.
     - If `auth-immediate-police-entry? = false`: `status = "waiting-freeze"`, `prep-timer = 180 s` (hold outer perimeter awaiting reinforcements/command before entering) `[AUTH, p. 38 (PDF 26)]` `[AMBIGUITY-22]`.
   - **Wave 2 (`4` officers, Pairs 2–3):**
     - Officer 3 & 4 (Pair 2): `role = "entry"` (reinforce active search or hold `"corridor-guard"` at Corridor Portal `(33, 24)` once Social Area is cleared `[AUTH, p. 49 (PDF 37)]`).
     - Officer 5: `role = "cordon"` at West Plaza approach if `auth-cordon-and-vma-warning? = true` (else `"entry"`).
     - Officer 6: `role = "ccp-guard"` protecting Outer CCP / Command Post if `auth-safe-approach-and-security? = true` `[AUTH, p. 42, 45 (PDF 30, 33)]` (else `"entry"`).
2. **Tactical Pair Cohesion (`auth-safe-approach-and-security?`):**
   - When `true`, entry officers paired by `pair-id` keep distance `<= 4 m` (lead pauses if partner lags > 4 m) and gain combat cover bonus (`m_posture = 0.55` vs perpetrator fire; `+0.10` accuracy synergy when both see perpetrator) `[AUTH, p. 35 (PDF 23)]` `[AMBIGUITY-21]`.
   - When `false`, officers move independently without pair cohesion or cover bonus.
3. **Hands-Empty Civilian Identification Delay (`civ-empty-hands-for-police?`) `[CIV, p. 1]` `[AMBIGUITY-15]`:**
   - While perpetrator is active, if an entry officer passes within `5 m` (with LoS) of an unverified indoor civilian (`not police-verified?`):
     - Mark `police-verified? = true`.
     - If `[hands-empty?] of c = false`: set officer's `id-delay-timer = 2` ticks (officer must pause to confirm civilian is not armed).
     - If `[hands-empty?] of c = true`: `0` tick delay.
4. **Search, Clearing, and Blueprint/Breaching Support (`auth-fire-facilitate-police?`) `[AUTH, p. 21, 38 (PDF 11, 26)]` `[AMBIGUITY-24]`:**
   - Each tick while advancing, every patch within `8 m` with `has-los? patch-here p` and `dist-perp-actual > 10` is marked `police-cleared? = true`.
   - **Target Navigation:**
     - If `intel-perp-patch != nobody` and `ticks - intel-perp-tick <= 30`: follow `dist-perp-intel` BFS directly toward `intel-perp-patch`. (If `intel-is-rumor? = true`, reaching `intel-perp-patch` and seeing no perpetrator clears the false intel after `5 s` search.)
     - Else: follow systematic `search-waypoints` through Social Area, Corridor segments, Alcoves (in Map B), and Classrooms.
   - **Blueprint Speed Factor:** Inside Corridor Wing (`pxcor >= 34`), effective speed is `move-speed * 1.0` if `auth-fire-facilitate-police? = true` and Fire has arrived/linked (blueprints shared), else `move-speed * 0.75` (`[AMBIGUITY-24]`).
   - **Door Breaching:** If Police need to inspect a locked classroom (`door-locked? = true`): `breach-timer = 3 s` if Fire breach support is active (`auth-fire-facilitate-police? = true`), else `12 s` `[AMBIGUITY-24]`.
5. **Active Engagement & Perpetrator Neutralization `[AUTH, p. 20, 38 (PDF 10, 26)]` `[AMBIGUITY-31]`:**
   - As soon as an entry officer has `has-los? patch-here ([patch-here] of perp)` and `distance perp <= 30 m`, officer stops advancing (`status = "engaging"`) and fires `1` aimed shot/tick:
     $$p_{\text{hit,police}}(d) = \text{clamp}\!\left(0.70 \cdot e^{-0.04 \cdot d} + b_{\text{pair}},\; 0.10,\; 0.85\right)$$
     where `b_pair = 0.10` if partner is within `4 m` with LoS and `auth-safe-approach-and-security? = true`, else `0.0`.
   - Each hit inflicts `50` damage on perpetrator (`2` hits neutralize perpetrator: `health <= 0` → `status = "neutralized"`, `perpetrator-neutralized? = true`, `neutralized-tick = ticks`) `[AMBIGUITY-31]`.
6. **Post-Neutralization Duties:** Entry officers do **not** stop to treat casualties while perpetrator is active (`bör initialt inte fastna hos enskilda individer` `[AUTH, p. 40 (PDF 28)]`). Once `perpetrator-neutralized? = true`, Police finish clearing remaining rooms, unlock sheltered classrooms, and perform `<C>A` hemorrhage control (`S-<C>ABCDE`, `15 s`) on nearby untreated casualties `[AUTH, p. 20 (PDF 10)]`.

---

### 7.10 Fire & Rescue and EMS Coordinated Care Chain (*Vårdkedjan* Steps 1–3) `[AUTH, p. 21, 47–51 (PDF 11, 35–39)]`

#### A. Fire & Rescue Roles (`5` firefighters)
- **Firefighter 1 (`role = "cordon-warn"`):** If `auth-cordon-and-vma-warning? = true`, establishes perimeter cordon at Main/North exterior approaches (`cordoned? = true` within `6 m`), turns back bystanders, and directs emerging civilians to safe zones `[AUTH, p. 21, 39 (PDF 11, 27)]`. Once `perpetrator-neutralized? = true`, transitions to `"warm-extract"`.
- **Firefighter 2 (`role = "breach-support"` if `auth-fire-facilitate-police? = true`, else `"warm-extract"`):** Relays blueprints & civilian witness sightings to Police and accompanies entry clearance to perform `3 s` door breaching (`dörrforcering`); assists extraction once doors/threat cleared `[AUTH, p. 21, 38 (PDF 11, 26)]`.
- **Firefighter 3 (`role = "lookout"` if `auth-safe-approach-and-security? = true` and `auth-warm-zone-joint-extraction? = true`, else `"warm-extract"`):** Moves with the Warm-Zone extraction team, maintains 360° threat watch, and blows whistle (`visselpipa`, `25 m` radius) to trigger immediate team retreat if Hot Zone approaches within `16 m` `[AUTH, p. 36 (PDF 24); p. 49 (PDF 37)]`.
- **Firefighters 4–5 (`role = "warm-extract"`):** Enter Warm Zone (if `auth-warm-zone-joint-extraction? = true`) or Cold Zone (once building Cold) to deliver `<C>A` first aid and physically extract casualties (Step 1 of *vårdkedjan*) to inner temporary cover (`tillfälligt skydd`, if corridor long) or directly to Outer CCP (`ccp-patch`) `[AUTH, p. 48–49 (PDF 36–37)]`.

#### B. EMS Roles (`8` paramedics across 2 waves) & Medical Direction Decision
- **Medic 1 (`role = "medical-lead"`):** Establishes prehospital command at `ccp-patch` within `10 s` of arrival and broadcasts `medical-direction-active? = true` (`medicinskt inriktningsbeslut`) activating physiological triage (`sållningstriage`) and rapid `<C>A` scoop-and-run transport when `auth-triage-and-c-abcde-care? = true` `[AUTH, p. 21, 48 (PDF 11, 36)]`.
- **Medics 2–3 (`role = "warm-extract"`):** Embed into joint Fire+EMS extraction teams (`samarbetsgrupper`) to perform on-site triage and `<C>A` care while Fire carries casualties out `[AUTH, p. 49 (PDF 37)]`.
- **Medics 4–8 (`role = "ccp-care"`):** Staff Outer CCP (`ccp-patch`), perform Step 2 `<C>ABCDE` stabilization (`30 s`), and load ambulances for Step 3 hospital transport (`snabb avtransport av skadade till sjukhus`) `[AUTH, p. 50–51 (PDF 38–39)]`.

#### C. Casualty Selection, Care, Extraction, and Ambulance Transport Logic (`auth-triage-and-c-abcde-care?`)
1. **Permissible Entry Zone:**
   - If `auth-warm-zone-joint-extraction? = true`: Fire/EMS extraction teams may enter any patch with `zone = "warm"` or `"cold"`. If their current patch flips to `zone = "hot"` (or lookout whistle sounds), immediately set `status = "retreating"` and move toward `ccp-patch` (carrying current casualty if already picked up) `[AUTH, p. 44 (PDF 32)]`.
   - If `auth-warm-zone-joint-extraction? = false`: Fire/EMS may enter ONLY `zone = "cold"` patches (cannot enter building until `perpetrator-neutralized? = true` and building is Cold) `[AMBIGUITY-25]`.
2. **Casualty Prioritization & Care Duration:**
   - **When `auth-triage-and-c-abcde-care? = true`:**
     - **Ignore `"deceased"`** completely (`avlidna ska inte flyttas till uppsamlingsplatser` `[AUTH, p. 40 (PDF 28)]`).
     - Select highest-priority accessible casualty in permitted zones: (1) untreated `"red"`, (2) `<C>A`-treated `"red"` awaiting extraction, (3) untreated `"yellow"`, (4) `"yellow"` awaiting extraction; tie-break by shortest distance `[AUTH, p. 48–50 (PDF 36–38)]`.
     - On reaching untreated casualty: apply `<C>A` care (`care-timer = 15 s`), set `triaged? = true`, `ca-treated? = true`, then immediately carry (`1.3 m/s`) along `dist-ccp` to `ccp-patch` `[AMBIGUITY-26]`.
   - **When `auth-triage-and-c-abcde-care? = false`:**
     - Select nearest unextracted casualty (regardless of Red vs Yellow; wastes `5 s` inspecting nearby `"deceased"` before leaving them) `[AMBIGUITY-26]`.
     - Spend `care-timer = 45 s` performing slow full on-scene stabilization before carrying casualty to `ccp-patch` `[AMBIGUITY-26]`.
3. **Step 3 — Ambulance Hospital Transport (`ccp-patch`) `[AUTH, p. 51 (PDF 39)]` `[AMBIGUITY-27]`:**
   - At `ccp-patch`, casualties receive Step 2 `<C>ABCDE` care (`30 s` if not yet stabilized) and queue for ambulances (`ambulances-available`, initial capacity `2` with EMS Wave 1 + `2` with EMS Wave 2 = `4` ambulances).
   - When `ambulances-available > 0` and at least one living casualty is ready at `ccp-patch`:
     - If `auth-triage-and-c-abcde-care? = true`: load highest-priority `"red"` casualty first (lowest `survival-timer`), else `"yellow"`.
     - If `auth-triage-and-c-abcde-care? = false`: load FIFO / arbitrary order.
     - Set casualty `in-hospital? = true`, `at-ccp? = false`, `casualties-in-hospital += 1`, decrement `ambulances-available` by `1`, and schedule ambulance return in `ambulance-return-queue` at `ticks + 360` (`6 min` round-trip hospital turnaround `[AMBIGUITY-27]`).

---

### 7.11 Stopping Conditions

The `go` loop terminates (`stop`) when **either** condition holds:
1. `ticks >= max-ticks` (default `1200` ticks = 20 minutes); **OR**
2. `perpetrator-neutralized? = true` **AND** `not any? civilians with [(health-state = "red" or health-state = "yellow") and not in-hospital?]` (all surviving injured casualties have been transported to hospital) **AND** `not any? civilians with [health-state = "uninjured" and ([is-indoor?] of patch-here) and action-state != "hidden"]` (any remaining uninjured sheltered civilians in unlocked/cleared rooms are counted as safe).

---

## Appendix A: Complete Ambiguity Registry (`[AMBIGUITY-01]`–`[AMBIGUITY-38]`)

Every parameter, operational threshold, or spatial/behavioral assumption not directly specified in `Authority_PDV_policies.pdf` or `Civilian_PDV_Policies.pdf` is explicitly documented below for full transparency and sensitivity testing.

| ID | Model Element / Parameter | Chosen Specification / Default | Rationale | Recommended Sensitivity Range |
|---|---|---|---|---|
| `[AMBIGUITY-01]` | World grid size, patch scale, non-wrapping topology, cover islands, no external data | `80 × 50` patches (`1 m × 1 m`), bounded, 6 social-area cover islands, standalone `.nlogox` | Standard pedestrian ABM resolution allowing realistic university atrium + corridor wing + exterior staging | Grid fixed for comparability; vary cover count `2–8` |
| `[AMBIGUITY-02]` | Temporal resolution, max horizon, sightline contrast expectation | `1 tick = 1 s`, `max-ticks = 1200` (20 min) | Matches "seconds or minutes" & `<15 min` PDV violence `[AUTH, p. 5 (PDF 1); p. 37 (PDF 25)]` plus rescue tail | `max-ticks`: `900–1800` |
| `[AMBIGUITY-03]` | Default fixed PRNG seed | `seed-value = 42` | Arbitrary deterministic integer for NetLogo 7.0.4 reproducibility | Multi-seed sweep (e.g., `1..50`) |
| `[AMBIGUITY-04]` | Initial indoor civilian count & spatial split | `num-civilians = 120` (60% Social Area, 15% Corridor/Alcove, 25% Classrooms) | Representative university midday occupancy; identical social density across Map A & Map B | `60–200` civilians |
| `[AMBIGUITY-05]` | Late-arriving outdoor student stream | `bystander-arrival-rate = 0.15/tick`, max `30` bystanders | Necessary to test perimeter cordoning (`spärra av`) `[AUTH, p. 39 (PDF 27)]` | `0.00–0.40/tick` |
| `[AMBIGUITY-06]` | Normalcy-bias reaction delay (`civ-immediate-action? = false`) | `UniformInt(5, 15)` s | Typical pre-movement milling/recognition delay in unprimed evacuations | `3–30` s |
| `[AMBIGUITY-07]` | Crowd avoidance weight & exterior dispersal distance | `w_crowd = 1.5`, local penalty `+0.6 * local-crowd`; exterior stop `>=12 m` (ON) vs `2–5 m` (OFF) | Operationalizes `undvik folksamlingar` & exit-mouth bottleneck effects | `w_crowd`: `0.5–3.0` |
| `[AMBIGUITY-08]` | Shelter trigger threshold, door locking, hidden reassessment interval, fallback milling | Blocked if threat `<20 m` ahead; lock classroom doors on entry; reassess every `5 s` when `dist-perp-actual > 22 m` | Operationalizes `sök skydd` & `var uppmärksam` without deadlocking hidden civilians | Reassessment: `3–15 s`; threat block: `12–25 m` |
| `[AMBIGUITY-09]` | Unsilenced phone ring probability, cooldown & hearing range | `p_ring = 0.025/tick`, `cooldown = 30 s`, audible `12 m` open / `8 m` through 1 wall | Operationalizes phone-ring concealment compromise `[CIV, p. 1]` | `p_ring`: `0.01–0.05/tick` |
| `[AMBIGUITY-10]` | Structured vs vague 112 call attempt rates | `0.25/tick` structured (ON) vs `0.08/tick` vague without weapon/coords (OFF) | Operationalizes complete vs incomplete 112 caller reporting | ON: `0.15–0.40`; OFF: `0.03–0.15` |
| `[AMBIGUITY-11]` | Civilian peer helping radius, speed boost, drag speed | Assist `yellow` within `4 m` (boost mobility `0.45 → 0.75`); drag `red` within `3 m` to cover `<= 5 m` at `1.2 m/s` | Operationalizes `hjälp dem som behöver` with realistic risk/time trade-off | Radius: `2–6 m` |
| `[AMBIGUITY-12]` | Cellular network capacity, non-essential call rate/duration, 112 drop curve | Capacity `40` calls; non-essential rate `0.06/tick`, duration `45 s`; `p_connect >= 0.15` | Captures local cell-tower saturation while preventing permanent zero-alarm deadlock | Capacity: `25–60`; call rate: `0.03–0.12` |
| `[AMBIGUITY-13]` | Civilian compliance with authority orders | `95%` (ON) vs `35%` (OFF) | Operationalizes `följ myndigheternas uppmaningar` across cordons, evacuation, and door unlock | OFF: `20%–50%` |
| `[AMBIGUITY-14]` | Unconfirmed rumor generation & adoption rates | `p_rumor = 0.015/tick` (≥ 15 m away from true shooter), peer adoption `0.50` | Operationalizes rumor distortion on civilian routing and 112/police intel | `p_rumor`: `0.005–0.03/tick` |
| `[AMBIGUITY-15]` | Empty-hands compliance (OFF) & police ID delay | `70%` holding objects when OFF; `2 s` police verification pause per unverified civilian within `5 m` | Operationalizes identification friction when police cannot instantly tell victim from shooter | Delay: `1–4 s` |
| `[AMBIGUITY-16]` | Exit familiarity when OFF & visual exit discovery radius | Only Main West Entrance `[0]` known initially; discover other exits via LoS `<= 10 m` or peer/authority warning | Captures classical evacuation familiarity bias vs habit of noting emergency exits | Discovery: `6–15 m` |
| `[AMBIGUITY-17]` | Pre-attack visible weapon approach distance & speed | Perpetrator walks `6 m` from `(4, 24)` to `(10, 24)` at `1.4 m/s` (`~4–5 s` pre-shot window) | Creates realistic early-detection window for `civ-report-suspicious-early?` | Approach: `4–12 m` |
| `[AMBIGUITY-18]` | SOS Alarm dispatch processing & mis-indexing lag | ON: `10 s` Police, `15 s` Fire/EMS; OFF: `+45 s` Police/EMS lag, Fire withheld until on-scene confirmation or 4 structured calls | Operationalizes *prio-prio-linjen* vs Kronan-style `normalinsats` mis-indexing | Mis-index lag: `30–90 s` |
| `[AMBIGUITY-19]` | Live 112 intelligence relay latency & acoustic triangulation noise | `5 s` Rakel relay latency (ON); `±6 m` gunshot localization noise (OFF) | Operationalizes Kronan 2015 live 112 tracking vs blind physical search | Relay lag: `2–15 s` |
| `[AMBIGUITY-20]` | Windshield report stop duration & siloed coordination delay | `5 s` standoff report + `15 s` joint command (ON) vs `+60 s` siloed coordination delay (OFF) | Operationalizes open RAPS/Rakel windshield broadcast vs delayed face-to-face link-up | Siloed lag: `30–120 s` |
| `[AMBIGUITY-21]` | Safe staging coordinates, pair cohesion distance, combat bonus | Covered staging `(4, 14)` / `(4, 34)` vs exposed `(4, 24)`; pair spacing `<= 4 m`, `+0.10` accuracy & `0.55` vs `0.85` exposure | Operationalizes covered `fordonsplacering`, pair work, and ambush exposure | Pair spacing: `3–6 m` |
| `[AMBIGUITY-22]` | Police entry prep time vs freeze-the-scene wait duration | Immediate entry `10 s` prep (ON) vs `180 s` perimeter hold awaiting reinforcements (OFF) | Operationalizes active immediate entry vs legacy `frysa läget` waiting posture | Freeze hold: `120–300 s` |
| `[AMBIGUITY-23]` | VMA/SMS issuance delay & civilian receipt probability | Issued `60 s` after PDV confirmation; `85%` of unaware civilians receive alert | Operationalizes Swedish VMA/SMS mass alerting pipeline | Delay: `30–120 s`; reach: `0.70–0.95` |
| `[AMBIGUITY-24]` | Blueprint corridor speed factor & door-breaching times | Unfamiliar corridor speed `0.75×` without blueprints; door breach `3 s` (Fire-assisted) vs `12 s` (manual police) | Operationalizes `ritningar` and `dörrforcering` facilitation `[AUTH, p. 21 (PDF 11); p. 38 (PDF 26)]` | Speed factor: `0.60–0.85`; breach: `2–5 s` vs `8–20 s` |
| `[AMBIGUITY-25]` | Dynamic Warm-Zone safety buffer distance | Warm Zone requires `police-cleared? = true`, no LoS to perpetrator, and `dist-perp-actual > 14 m` | Operationalizes `tillräckligt säkert` / `varm zon` dynamically behind advancing police | Buffer: `10–20 m` |
| `[AMBIGUITY-26]` | Triage/care timers & untriaged stabilization duration | Triage `5 s`, rapid `<C>A` `15 s`, CCP `<C>ABCDE` `30 s` (ON) vs slow `45 s` field care + `5 s` wasted on deceased (OFF) | Operationalizes `sållningstriage` and rapid `<C>A` vs untriaged stay-and-play care | `<C>A`: `10–25 s`; OFF care: `30–60 s` |
| `[AMBIGUITY-27]` | Ambulance fleet size & hospital round-trip turnaround | `4` ambulances (`2` per EMS wave), `360 s` (6 min) round-trip turnaround | Urban Swedish university city ambulance cycle capacity | Fleet: `2–6`; turnaround: `240–600 s` |
| `[AMBIGUITY-28]` | Gunshot wound severity split & untreated survival times | `25%` instant fatal, `45%` Red (`Normal(420,90)` s, clamped `180–720`), `30%` Yellow (`Normal(900,180)` s, clamped `480–1500`) | Reflects elevated torso/vascular mortality noted in `[AUTH, p. 48 (PDF 36)]` | Red mean: `300–600 s` |
| `[AMBIGUITY-29]` | `<C>A` and `<C>ABCDE` physiological deterioration multipliers | `<C>A`: `0.30/tick` (Red), `0.10/tick` (Yellow); `<C>ABCDE`: `0.15/tick` (Red), `0.05/tick` (Yellow) | Captures life-extending hemorrhage control while preserving necessity of hospital surgery | Red `<C>A`: `0.20–0.45/tick` |
| `[AMBIGUITY-30]` | Pedestrian running/walking speeds & crowd impedance curve | Running `Uniform(2.6, 3.6) m/s`, walking `0.45×`, crowd slowdown `max(0.35, 1 - 0.08*(crowd-2))` | Standard Fruin/SFPE pedestrian evacuation speeds and density impedance | Crowd slope: `0.05–0.12` |
| `[AMBIGUITY-31]` | Perpetrator & responder health/damage and police accuracy curve | Health `100`; police hit `50` dmg (`2` hits neutralize), perp hit on responder `35` dmg; `p_hit,police = clamp(0.70*e^(-0.04*d) + b_pair, 0.10, 0.85)` | Produces realistic short close-quarters firefights without single-tick randomness artifacts | Hits to neutralize: `1–3` |
| `[AMBIGUITY-32]` | Perpetrator firearm characteristics, movement speed & hit curve | `30`-round mag, `4 s` reload, up to `2` shots/s, `move-speed = 1.6 m/s`, `p_hit = clamp(0.75*e^(-0.045*d)*m_posture, 0.05, 0.85)` | Grounded in semi-automatic/rifle scenario (`AK-47` example `[AUTH, p. 66 (PDF 42)]`) | Fire rate: `1–3` shots/s; decay: `0.03–0.06` |
| `[AMBIGUITY-33]` | Perpetrator locked-door breaching duration | `15 s` to force/shoot through locked classroom door (only if alerted by phone ring inside) | Makes locked classrooms effective shelter unless acoustically compromised | Breach time: `10–30 s` |
| `[AMBIGUITY-34]` | Police wave sizes, travel times & tactical movement speed | Wave 1: `2` officers (`+120 s`); Wave 2: `4` officers (`+270 s`); speed `2.2 m/s` | Typical urban Swedish municipal police response profile | Wave 1 travel: `90–240 s` |
| `[AMBIGUITY-35]` | Fire/Rescue crew size, travel time & carry speed | `5` firefighters (`+180 s` after dispatch); `2.4 m/s` unloaded, `1.3 m/s` carrying casualty | Standard Swedish municipal `basbil` crew (`1+4`) | Travel: `150–300 s` |
| `[AMBIGUITY-36]` | EMS wave sizes, travel times & carry speed | Wave 1: `4` medics/`2` ambulances (`+180 s`); Wave 2: `4` medics/`2` ambulances (`+330 s`); `2.4 m/s` unloaded, `1.3 m/s` carrying | Standard urban regional ambulance staging | Wave 1 travel: `150–300 s` |
| `[AMBIGUITY-37]` | Visual range & acoustic radii (gunshot, voice, whistle) | Visual `35 m` (`0.25 m` ray step); gunshot `45 m`/indoor; voice `8 m` (`4 m` through 1 wall); whistle `25 m` | Realistic indoor acoustic propagation for university concrete/plaster walls | Visual: `25–45 m`; voice: `6–12 m` |
| `[AMBIGUITY-38]` | BFS pathfinding neighborhood & locked-door path planning | 4-neighbor (`neighbors4`) BFS; locked doors passable for planning fields, enforced at movement step | Guarantees fast, deadlock-free navigation around crooked bends in pure NetLogo 7.0.4 | Fixed algorithmic choice |

---

## Appendix B: NetLogo 7.0.4 Implementation Blueprint (Direct LLM Translation Guide)

To translate this ODD specification directly into an executable NetLogo 7.0.4 `.nlogox` model:
1. **File Format & Compatibility:** Save as `.nlogox` (XML 1.0 NetLogo 7 format) or write clean `.nls`/Code-tab NetLogo 7.0.4 syntax using strictly modern `[var] of agent` syntax (never legacy `-of` or `values-from`) and built-in primitives only (`breed`, `globals`, `patches-own`, `<breed>-own`, `random-seed`, `new-seed`, `neighbors4`, `lput`, `first`, `but-first`, `patch`, `distance`, `face`, `fd`, `tick`, `reset-ticks`, `clear-all`). No extensions are required.
2. **World Settings in View Widget:** `min-pxcor = 0`, `max-pxcor = 79`, `min-pycor = 0`, `max-pycor = 49`, `wrappingAllowedInX = false`, `wrappingAllowedInY = false`, `patch-size = 10` (or `9` for 1080p screens).
3. **Recommended Interface Layout:**
   - **Left Column (Simulation & Map Controls):** `setup` button, `go` (forever) button, `step` (single-tick) button, `use-crooked-corridor?` switch, `use-fixed-seed?` switch, `seed-value` input, `num-civilians`, `bystander-arrival-rate`, `max-ticks` sliders.
   - **Center:** 2D View (`80 × 50`) + 4 Plots below (Civilian Status, Care-Chain Progress, Network Load, Zone Dynamics) + Key Outcome Monitors (`active-seed`, `ticks`, `count-deceased`, `count-preventable-deaths`, `time-to-neutralization`, `mean-time-to-hospital`, `calls-112-drop-rate`, `phone-compromise-events`).
   - **Right Panel — Column 1 (Civilian Policy Switches `[CIV]`):** All 14 `civ-*?` switches listed in Section 2.2B.
   - **Right Panel — Column 2 (Authority Policy Switches `[AUTH]`):** All 9 `auth-*?` switches listed in Section 2.2C.
4. **Visual Color Coding Convention (Suggested):**
   - Patches: `"wall"` = black (`0`), `"cover"` = brown (`34`), `"social"` = light gray (`9`), `"corridor"` = gray (`7`), `"alcove"` = pale cyan (`88`), `"room"` = pale yellow (`48`), `"door"` = orange (`25`, dark red `13` when locked), `"exit"` = lime (`65`), `"outdoor"` = pale green (`58`); overlay subtle red/yellow tint on walkable indoor patches when `zone = "hot"` / `"warm"`.
   - Turtles: `perpetrators` = red `"person"` (size `1.5`); `civilians` = blue/white `"person"` (uninjured), yellow (Yellow), orange-red (Red), dark gray `"x"` (Deceased), green (Evacuated); `police-units` = navy blue `"person police"` or `"triangle"` (size `1.4`); `fire-units` = orange `"person"` (size `1.4`); `ems-units` = lime/white `"person"` with cross (size `1.4`).
5. **Recommended BehaviorSpace Experiment Template:** Cross `use-crooked-corridor?` (`[false true]`) × baseline all-ON vs single-switch ablations (one policy OFF at a time) × `seed-value` (`1..30`) to obtain statistically powered paired comparisons across identical initial seeds.

---

## Self-Verification Check

A structured verification was performed against (1) the Grimm et al. (2020) ODD protocol, (2) policy traceability to both attached Swedish PDFs, and (3) direct NetLogo 7.0.4 translatability.

### 1. ODD Protocol (Grimm et al., 2020) Compliance Audit
- [x] **Element 1 — Purpose and Patterns:** Explicitly states comparative policy & spatial purpose (Section 1.1) and defines 7 concrete empirical/doctrinal evaluation patterns following Pattern-Oriented Modeling (Section 1.2).
- [x] **Element 2 — Entities, State Variables, and Scales:** Specifies spatial/temporal scales (`80 × 50`, `1 m`, `1 s`), all global/interface variables (Section 2.2), patch state variables (Section 2.3), all 5 agent breeds with complete state schemas (Section 2.4), and exact verified coordinate specifications for both maps (Section 2.5).
- [x] **Element 3 — Process Overview and Scheduling:** Provides an unambiguous 14-step sequential per-tick schedule (`go`) clarifying asynchronous `ask` shuffling and termination conditions.
- [x] **Element 4 — Design Concepts:** Explicitly covers all 11 Grimm et al. (2020) sub-elements (Basic Principles, Emergence, Adaptation, Objectives, Learning, Prediction, Sensing, Interaction, Stochasticity, Collectives, Observation).
- [x] **Element 5 — Initialization:** Specifies exact deterministic `setup` order including `random-seed`, map carving, BFS precomputation, comparable civilian distribution across both maps, and perpetrator waypoints.
- [x] **Element 6 — Input Data:** Explicitly declares zero external time-series input files for standalone `.nlogox` portability.
- [x] **Element 7 — Submodels:** Provides exact equations, probabilities, timers, and algorithmic rules across 11 submodels (7.1–7.11) with no hand-waving or missing formulas.

### 2. Policy Traceability & Ambiguity Marking Audit
- [x] **Civilian Policy Coverage (`[CIV, p. 1]`):** Every actionable guidance rule in `Civilian_PDV_Policies.pdf` (act immediately, flee, avoid crowds, seek shelter/stay calm/alert, silence phone & don't call risk zone, alert 112 with details, warn others, help others, avoid unnecessary calls/network overload, follow authority orders, don't share unconfirmed info, keep hands empty for police, note emergency exits, report suspicious weapons early, secondary hazard vigilance) is traced to `[CIV, p. 1]` and assigned an explicit toggleable switch or documented scope mapping.
- [x] **Authority Policy Coverage (`[AUTH, p. X (PDF Y)]`):** Covers all relevant Phases 1–5 rules across `Authority_PDV_policies.pdf` (PDV definition & patterns, Hot/Warm/Cold zoning & *tillräckligt säkert*, SOS Alarm *prio-prio-linjen*/*medlyssning* & Kronan mis-indexing/live 112 tracking, windshield report & Rakel *samlad lägesbild*, safe covered vehicle staging & security lookout *visselpipa*, immediate independent police entry vs *frysa läget*, perimeter cordoning & VMA/SMS, Fire/Rescue blueprints & *dörrforcering*, joint Warm-Zone extraction *samarbetsgrupper*, medical direction decision, *sållningstriage*, `<C>A`/`<C>ABCDE` care, deceased non-movement, and hospital transport *vårdkedjan* Steps 1–3). Non-applicable multi-actor/explosive/Phase-6 elements are explicitly listed as out-of-scope.
- [x] **Ambiguity Transparency:** All 38 non-policy modeling assumptions, quantitative parameters, and operational thresholds are marked inline (`[AMBIGUITY-01]`–`[AMBIGUITY-38]`) and indexed with defaults and sensitivity ranges in Appendix A.

### 3. Direct NetLogo 7.0.4 Translation Readiness Audit
- [x] **Reproducibility:** Explicit `use-fixed-seed?` switch, `seed-value` input, `active-seed` recorder, and `random-seed` initialization order specified.
- [x] **Map Comparability & Watertight Geometry:** Map A (Straight Corridor, `1,502 m²`, pairwise LoS `1.000`) and Map B (Crooked Corridor with 4 Recessed Alcoves, `1,500 m²`, pairwise LoS `0.308`) share identical Big Social Area (`716 m²` + `32 m²` cover), identical 4 exits (`10` patches), identical 6 classroom count (`12` door patches), `0` unreachable patches, and `0` wall/room leaks—verified computationally prior to finalizing coordinates.
- [x] **Switch Safety / Non-Deadlock Verification:** Verified extreme toggle combinations:
  - All Civilian switches `false`: civilians still eventually place vague 112 calls (`p_attempt = 0.08/tick`), cellular `p_connect >= 0.15` prevents zero-alarm lockup, and authorities still respond and resolve the incident.
  - All Authority switches `false`: Police still deploy after mis-indexing (`+45 s`) and freeze hold (`180 s`), neutralize perpetrator via physical search, and Fire/EMS enter once Cold to extract survivors.
- [x] **NetLogo 7.0.4 Syntax & Runtime Viability:** Uses pure built-in NetLogo 7.0.4 primitives (`[prop] of agent`, `neighbors4`, `random-seed`, `new-seed`, `.nlogox` XML target), no external extensions, corner-safe ray-stepped movement, and cached BFS distance fields for fast multi-seed BehaviorSpace sweeps.

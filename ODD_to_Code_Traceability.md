# ODD-to-Code Traceability Table & Self-Verification Report

- **Specification Source:** [ODD_Specification_v1.md](file:///home/c21tsm/pdv-abm/ODD_Specification_v1.md) (Grimm et al., 2020 ODD protocol)
- **NetLogo 7.0.4 Implementation:** [PDV_University_ABM.nlogox](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox) (4,323 lines, standalone `.nlogox` XML model, zero external extensions)
- **Verification Runtime:** Actual **NetLogo 7.0.4** headless engine (`org.nlogo.headless.Main`, `netlogo-7.0.4.jar`)

---

## 1. Status Legend

| Status | Meaning |
|---|---|
| **Implemented** | Fully implemented strictly per `ODD_Specification_v1.md` with exact identifiers, equations, parameters, and scheduling order. |
| **Partial implementation** | Core ODD mechanism implemented faithfully, with a minimal structural/operational assumption required because a detail was omitted or left unparameterized in the specification; explicitly marked with `[Spec Gap: (reason)]`. |
| **Missing** | Required ODD element not implemented (marked with `[Spec Gap: (reason)]`). *(Count of required ODD items missing: **0**.)* |

---

## 2. Complete ODD-to-Code Traceability Table

### 2.1 Section 1 — Purpose and Patterns

| ODD Ref | ODD Specification Item | Code Location (`PDV_University_ABM.nlogox`) | Status | Notes / Spec Gap |
|---|---|---|---|---|
| 1.1 | Comparative policy & spatial evaluation (14 Civilian switches, 9 Authority switches, Map A vs. Map B, seeded reproducibility, BehaviorSpace templates) | [Widgets](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3879-L4105), [Experiments](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L4216-L4322) | Implemented | Full standalone `.nlogox` with paired `Baseline_MapA_vs_MapB` and `Policy_Ablation_Template` experiments. |
| 1.2 (P1) | Acute Duration Pattern (`< 900 s`, interrupted by responders) | [step-perpetrator](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1731-L1900), [engage-perpetrator-as-police](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L2993-L3025) | Implemented | Verified in NetLogo 7.0.4: baseline neutralization `146–277 s` across seeds `1–5` & `42`. |
| 1.2 (P2) | Active vs. Freeze-the-Scene Mortality Contrast | [spawn-responders](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1410-L1480), [step-police](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L2776-L2805) | Implemented | Verified: disabling `auth-immediate-police-entry?` doubles neutralization time (`162 → 354 s` Map A; `182 → 371 s` Map B). |
| 1.2 (P3) | Live 112 Intelligence Tracking Effect | [update-network-and-sos](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1326-L1405), [attempt-112-call](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L2224-L2267) | Implemented | Verified: disabling `auth-relay-live-112-updates?` delays Map B neutralization by `+85 s` (`182 → 267 s`). |
| 1.2 (P4) | Severe Trauma & Rapid Care-Chain Sensitivity (`<C>A`, Warm Zone, Triage, Transport) | [apply-gunshot-to-civilian](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1944-L2000), [step-extraction-responder](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3264-L3460), [step-ems](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3466-L3634) | Implemented | Verified: Warm-Zone OFF adds preventable death on Map A; Triage OFF increases `mean-time-to-ca` (`163.4 → 186.2 s`). |
| 1.2 (P5) | Communication & Network Degradation Pattern | [update-network-and-sos](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1326-L1405), [step-civilian-sensing](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L2110-L2222) | Implemented | Verified: disabling `civ-avoid-network-overload?` causes `60.4%–63.3%` 112 drop rate and higher casualties (`12 → 20` Map A). |
| 1.2 (P6) | Concealment & Acoustic Compromise Pattern | [step-civilian-sensing](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L2140-L2162), [step-perpetrator](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1805-L1855) | Implemented | Verified: disabling `civ-silence-phones?` triggers `2–3` phone compromises and raises Map A fatalities (`12 → 17`). |
| 1.2 (P7) | Sightline Geometry Contrast Pattern (Map A vs. Map B) | [build-map-a-wing](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L476-L502), [build-map-b-wing](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L504-L544), [has-los?](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L790-L814) | Implemented | Verified: Map B slows search (`~200 s` vs `~173 s`) while sharply reducing fatalities in low-compliance regimes (`47` vs `78` in All-23-OFF). |

---

### 2.2 Section 2 — Entities, State Variables, and Scales

| ODD Ref | ODD Specification Item | Code Location (`PDV_University_ABM.nlogox`) | Status | Notes / Spec Gap |
|---|---|---|---|---|
| 2.1 | World `80 × 50` (`0..79`, `0..49`), non-wrapping (`false`/`false`), `1 patch = 1 m`, `1 tick = 1 s`, `max-ticks = 1200` | [view widget](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3903), [max-ticks slider](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3893) | Implemented | Exact world coordinates and non-wrapping settings verified in NetLogo 7.0.4. |
| 2.2A | 2 Map/Seed Switches (`use-crooked-corridor?`, `use-fixed-seed?`) + 4 Inputs/Sliders (`seed-value`, `num-civilians`, `bystander-arrival-rate`, `max-ticks`) | [Left Column Widgets](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3886-L3893) | Implemented | Exact variable names, widget types, bounds, steps, and defaults. |
| 2.2B | All 14 Civilian Policy Switches (`civ-immediate-action?` through `civ-report-suspicious-early?`, default `true`) | [Right Panel Col 1](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L4010-L4024) | Implemented | All 14 switches wired to their exact behavioral ON/OFF rules. |
| 2.2C | All 9 Authority Policy Switches (`auth-prio-dispatch-all-agencies?` through `auth-triage-and-c-abcde-care?`, default `true`) | [Right Panel Col 2](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L4027-L4036) | Implemented | All 9 switches wired to their exact behavioral ON/OFF rules. |
| 2.2D | Internal Global State Variables (`globals [...]`) | [globals](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L13-L87) | Partial implementation | All 53 specified globals implemented identically. `[Spec Gap: SG-01 — Section 7.5E requires prioritizing direct police visual contact within 5 s over 112 relays without declaring a global timestamp; added last-police-visual-tick]` and `[Spec Gap: SG-11 — Added last-bfs-nav-target / last-bfs-nav-avoid-hot? plus static geometry caches strictly derived from Section 2.5 to prevent O(N²) scans]`. |
| 2.3 | Patch Entity (`patches-own`) — 21 specified variables (`space-type`..`local-crowd`) | [patches-own](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L95-L123) | Partial implementation | All 21 specified patch variables implemented verbatim. `[Spec Gap: SG-05 — Exact spatial predicate setting corridor-guarded? = true is not formally parameterized in Section 2.3/7.8.3; implemented as police-cleared indoor patches behind advancing/corridor-guard police (higher dist-perp-actual than closest active indoor police) or Social Area patches when a corridor-guard holds (33,24)]` and `[Spec Gap: SG-07/SG-11 — Added dist-nav (plus static caches min-exit-euclid-dist and base-pcolor) for on-demand shortest-path navigation around Map B crooked bends]`. |
| 2.4 (Breed 1) | `civilians` (`civilian`) — all 36 specified state variables | [civilians-own](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L125-L174), [init-civilian-vars](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L622-L668) | Partial implementation | All 36 specified variables implemented verbatim. `[Spec Gap: SG-02 — Section 7.5B specifies follow-up 112 reports (>=8 m shift, 20 s cooldown) without declaring variables in Section 2.4; added last-reported-perp-patch and followup-112-cooldown]`, `[Spec Gap: SG-04 — Per-encounter compliance & 2–5 m exterior stop distance memory omitted from Section 2.4; added cordon-checked?, order-check-cooldown, exterior-stop-dist so 95% vs 35% compliance does not collapse via per-tick re-rolls]`, `[Spec Gap: SG-13 — Added claimed-by and ccp-arrival-tick for responder reservation and strict FIFO ambulance loading when triage is OFF]`. |
| 2.4 (Breed 2) | `perpetrators` (`perpetrator`) — all 12 specified state variables | [perpetrators-own](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L176-L191), [spawn-perpetrator](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L670-L691) | Partial implementation | All 12 specified variables implemented verbatim. `[Spec Gap: SG-07 — Section 7.6.4 instructs perpetrator to check unlocked classrooms during sweeps without declaring visited-room memory; added checked-rooms list to prevent repeated doorway oscillation]`. |
| 2.4 (Breed 3) | `police-units` (`police-unit`) — all 13 specified state variables | [police-units-own](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L193-L211), [spawn-responders](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1414-L1486) | Partial implementation | All 13 specified variables implemented verbatim. `[Spec Gap: SG-03 — Section 7.9.4 specifies a 5 s search timer to clear false rumor intel without declaring a timer variable; added rumor-search-timer (plus breaching-door-patch to track which locked door is being breached)]`. |
| 2.4 (Breed 4) | `fire-units` (`fire-unit`) — all 9 specified state variables | [fire-units-own](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L213-L225), [spawn-responders](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1489-L1525) | Partial implementation | All 9 specified variables implemented verbatim. `[Spec Gap: SG-13 — Added assigned-casualty to match ems-units and prevent multiple firefighters converging on the same casualty]`. |
| 2.4 (Breed 5) | `ems-units` (`ems-unit`) — all 10 specified state variables | [ems-units-own](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L227-L238), [spawn-responders](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1528-L1582) | Implemented | All 10 specified variables implemented verbatim. |
| 2.5 (Shared) | Shared outer walls (`10..71, 7..42`), Big Social Area (`716` walkable + `32` cover), 4 Exits (`10` patches), Corridor Portal (`33, 23..26`), Exterior Staging/CCP/Command coords | [build-university-map](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L333-L474) | Implemented | Computationally verified in NetLogo 7.0.4: exact match on every patch count and coordinate. |
| 2.5 (Map A) | Straight Corridor (`34..70, 23..26`, `152 m²` w/ portal), 6 Classrooms (`612 m²`), 6 Doors (`12` patches), `0` Alcoves | [build-map-a-wing](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L476-L502) | Implemented | Verified in NetLogo 7.0.4: `1502 m²` walkable indoor, portal-to-east BFS = `38 m`, mean exit dist = `18.54 m`, `0` unreachable. |
| 2.5 (Map B) | Crooked Corridor (`7` segments, `248 m²` w/ portal), 4 Recessed Alcoves (`24 m²`), 6 Classrooms (`490 m²`), 6 Doors (`12` patches) | [build-map-b-wing](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L504-L544) | Implemented | Verified in NetLogo 7.0.4: `1500 m²` walkable indoor, portal-to-east BFS = `56 m`, mean exit dist = `20.48 m`, `0` unreachable. |

---

### 2.3 Section 3 — Process Overview and Scheduling (14-Step `go` Loop)

| ODD Ref | ODD Step / Procedure | Code Location (`PDV_University_ABM.nlogox`) | Status | Notes / Spec Gap |
|---|---|---|---|---|
| 3 (Order) | Fixed 14-step deterministic per-tick phase schedule inside `go` | [go](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L728-L772) | Implemented | Exact 14-step order preserved verbatim. |
| 3 (Step 1) | `update-crowd-and-bfs` | [update-crowd-and-bfs](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1257-L1297) | Implemented | Updates `local-crowd` across self + 8 Moore neighbors, refreshes `dist-perp-actual` (>= 2 m shift) and `dist-perp-intel` on change. |
| 3 (Step 2) | `spawn-bystanders` | [spawn-bystanders](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1303-L1320) | Implemented | Bernoulli `bystander-arrival-rate` up to `max-bystanders = 30` on exact West/North/South boundary ranges. |
| 3 (Step 3) | `update-network-and-sos` | [update-network-and-sos](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1326-L1405) | Implemented | Resets `active-112-calls`, decays non-essential timers, processes `pending-112-relays`, SOS PDV indexing/dispatch, and `+60 s` VMA timer. |
| 3 (Step 4) | `spawn-responders` | [spawn-responders](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1410-L1606) | Implemented | Spawns Police W1/W2, Fire, EMS W1/W2 on exact travel delays, updates `two-agencies-arrived-tick`, returns ambulances from `ambulance-return-queue`. |
| 3 (Step 5) | `update-zones-and-command` | [update-zones-and-command](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1612-L1725) | Partial implementation | Implements windshield report, joint command, blueprints, on-scene PDV confirm, and dynamic Hot/Warm/Cold zoning. `[Spec Gap: SG-05]` and `[Spec Gap: SG-06 — Outdoor patches <= 8 m of Main Entrance (10,24) without direct LoS are unspecified in Section 7.8.3; classified as "warm" when Warm-Zone extraction is active and perpetrator > 14 m away, else "hot"]`. |
| 3 (Step 6) | `step-perpetrator` | [step-perpetrator](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1731-L1900) | Implemented | Approach, reload, prioritized firing, breach on phone ring, sound investigation, indoor sweep & reversal. |
| 3 (Step 7) | `step-civilian-sensing` | [step-civilian-sensing](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L2018-L2222) | Implemented | Visual/gunshot/VMA/peer/authority awareness, exit discovery, rumor spread, phone compromise, non-essential calls, 112 initial & follow-up calls. |
| 3 (Step 8) | `step-civilian-actions` | [step-civilian-actions](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L2282-L2512) | Implemented | Reaction delay, outdoor evacuation/dispersal, bystander cordon compliance, peer helping, authority overrides, *Fly – Sök skydd – Larma*, hidden reassessment, door locking/unlocking. |
| 3 (Step 9) | `step-police` | [step-police](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L2776-L3120) | Implemented | Staging/freeze hold, cordon/CCP-guard/corridor-guard, pair cohesion, hands-empty ID check, blueprint speed & breaching, combat engagement, post-neutralization `<C>A` care. |
| 3 (Step 10) | `step-fire` | [step-fire](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3126-L3460) | Implemented | Lookout whistle, Hot-Zone retreat, exterior cordon/warn, breach/witness support, Warm/Cold-Zone `<C>A` & extraction. |
| 3 (Step 11) | `step-ems` | [step-ems](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3466-L3634) | Implemented | Medical lead & `medical-direction-active?`, embedded Warm-Zone medics, Outer CCP triage & `<C>ABCDE`, prioritized/FIFO ambulance loading. |
| 3 (Step 12) | `step-casualty-physiology` | [step-casualty-physiology](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3637-L3650) | Implemented | Per-tick `survival-timer` decrement by `deterioration-rate`, transition to `"deceased"` with `preventable-death? = true` and clean pointer release. |
| 3 (Step 13) | `update-visuals-and-metrics` | [update-visuals-and-metrics](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3655-L3767) | Implemented | Patch zone tints, turtle shapes/colors per Appendix B.4, and `tick`. |
| 3 (Step 14) | `check-stop-condition?` | [check-stop-condition?](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3773-L3782) | Implemented | Exact stopping criteria from Section 7.11 (checked both at start/end of `go` and in BehaviorSpace `<exitCondition>`). |

---

### 2.4 Section 4 — Design Concepts & Observation

| ODD Ref | ODD Specification Item | Code Location (`PDV_University_ABM.nlogox`) | Status | Notes / Spec Gap |
|---|---|---|---|---|
| 4.1–4.10 | Basic Principles, Emergence, Adaptation, Objectives, Learning (in-episode situational updating), Prediction, Sensing, Interaction, Stochasticity (seeded PRNG only), Collectives (police pairs, joint teams, classroom lock groups) | Distributed across Submodels [L778-L3650](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L778-L3650) | Implemented | Strictly uses NetLogo built-in PRNG governed by `random-seed active-seed`; zero ungrounded mechanisms added. |
| 4.11 (Reporters) | All 12 Output Reporters (`count-deceased`, `count-preventable-deaths`, `count-injured-survived`, `count-uninjured-evacuated`, `count-responder-casualties`, `time-to-first-112`, `time-to-neutralization`, `mean-time-to-ca`, `mean-time-to-hospital`, `calls-112-drop-rate`, `phone-compromise-events`, `bystanders-turned-away`) | [Observation Reporters](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3788-L3877), [Monitors](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3896-L3919) | Implemented | Exact names, guarded so GUI monitors evaluate cleanly even before `setup` is clicked. |
| 4.11 (Plots) | All 4 Standard NetLogo Plots (Civilian Status Over Time, Care-Chain Progress, Cellular Network Load vs. 112 Drops, Zone Dynamics) | [Plots](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3922-L4007) | Implemented | Exact pen sets specified in Section 4.11. |

---

### 2.5 Sections 5 & 6 — Initialization and Input Data

| ODD Ref | ODD Specification Item | Code Location (`PDV_University_ABM.nlogox`) | Status | Notes / Spec Gap |
|---|---|---|---|---|
| 5.1 | `clear-all`, deterministic `use-fixed-seed?` / `seed-value` vs `new-seed`, `random-seed active-seed` | [setup](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L244-L253) | Implemented | Verified 100% bitwise reproducible (`use-fixed-seed? = true`) and distinct random seeds (`use-fixed-seed? = false`). |
| 5.2 | Initialize all globals (`-1`, `false`, `0`, `network-capacity = 40`, `max-bystanders = 30`, `ambulances-available = 0`, queues, `nobody`) | [setup](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L255-L309) | Implemented | Exact initial values. |
| 5.3 | Construct Map A or Map B, `exit-patches-list`, operational key patches | [build-university-map](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L333-L474) | Implemented | Exact coordinates and lists. |
| 5.4 | Precompute 6 static 4-neighbor BFS fields (`dist-exit-0..3`, `dist-ccp`, `dist-shelter`) | [precompute-static-bfs](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L574-L586) | Implemented | Exact 4-neighbor (`neighbors4`) BFS over walkable patches. |
| 5.5 | Spawn `num-civilians` (60% Social, 15% Corridor/Alcove, 25% evenly across 6 classrooms) with exact initial variable schemas | [spawn-initial-civilians](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L588-L620), [init-civilian-vars](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L622-L668) | Implemented | Exact spatial split and initial distributions (`Uniform(2.6, 3.6)`, `5 + random 11`, etc.). |
| 5.6 | Spawn 1 perpetrator at `patch 4 24` with exact sweep waypoints (and matching Police search waypoints + room doors + Map B alcoves) | [spawn-perpetrator](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L670-L720) | Implemented | Exact coordinates for both Map A and Map B. |
| 5.7 | Initial `dist-perp-actual` BFS + `reset-ticks` | [setup](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L321-L327) | Implemented | Calls `update-visuals` then `reset-ticks`. |
| 6 | Zero external input files (standalone `.nlogox`) | Entire model | Implemented | Pure self-contained NetLogo 7.0.4 `.nlogox` file. |

---

### 2.6 Section 7 — Submodels (7.1–7.11)

| ODD Ref | Submodel & Rule | Code Location (`PDV_University_ABM.nlogox`) | Status | Notes / Spec Gap |
|---|---|---|---|---|
| 7.1A | Ray-casted `has-los? [p1 p2]` (`0.25 m` step, max `35 m`, blocked by `"wall"`, `"cover"`, locked `"door"`) | [has-los?](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L790-L814) | Implemented | Exact step size and blocking rules. |
| 7.1B | `wall-count-between [p1 p2]` (`0.5 m` step) + acoustic audibility rules (gunshot `45 m`/indoor, voice `8/4 m`, phone `12/8 m`, whistle `25 m`) | [wall-count-between](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L816-L868), [step-fire lookout](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3132-L3139) | Implemented | Exact distance thresholds and wall counts. |
| 7.1C | Exact 4-neighbor BFS (`compute-bfs`) treating locked doors as passable for planning | [compute-bfs](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L872-L976) | Implemented | Uses wave-frontier `patch-set` expansion (mathematically identical to FIFO queue BFS, O(N) runtime). |
| 7.1D | Helper reporters `clamp [x lo hi]` and `dist-to-exit-id [eid]` | [clamp / dist-to-exit-id](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L778-L788) | Implemented | Exact helper definitions. |
| 7.2 | Corner-safe movement (`k = ceiling(step-dist/0.5)` sub-steps, orthogonal intermediate check on diagonals) & crowd congestion factor `max(0.35, 1 - 0.08 * max(0, crowd - 2))` | [crowd-factor..execute-corner-safe-substep](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L988-L1119) | Implemented | Exact formula, sub-stepping, diagonal corner check, and fallback orthogonal neighbor. |
| 7.3 | Civilian perception (visual/pre-shot, gunshot, peer warning, VMA `0.85`, authority verbal), reaction delay, visible exit discovery (`<= 10 m`), rumor generation (`0.015/tick`, `>= 15 m`) & spread (`0.50` within `8 m`), unsilenced phone compromise (`0.025/tick`, `30 s` cooldown) | [step-civilian-sensing](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L2018-L2222) | Implemented | All probabilities, radii, cooldowns, and toggle behaviors match Section 7.3 verbatim. |
| 7.4.1 | Outdoor post-evacuation behavior (`>= 3 m` evacuated, `>= 12 m` & `local-crowd <= 3` vs `2–5 m` clustering; `yellow` moves to CCP) | [step-outdoor-evacuee](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L2585-L2631) | Partial implementation | Exact distances and CCP routing. `[Spec Gap: SG-04 — Individual stop distance within 2–5 m stored in exterior-stop-dist on spawn]`. |
| 7.4.2 | Late-arriving bystanders walking to `(10, 24)`, cordon/VMA compliance (`0.95` vs `0.35`), transition to fleeing on gunshot/sight | [step-outdoor-bystander](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L2514-L2572) | Partial implementation | Exact compliance rates and cordon detection. `[Spec Gap: SG-10 — Outdoor fleeing target for aware bystanders not explicitly distinguished from indoor exit-seeking; implemented as fleeing directly toward nearest world edge away from building]` and `[Spec Gap: SG-12 — Post-neutralization unaware bystanders stop outside perimeter so they do not re-enter the cleared building and block Stopping Condition 2]`. |
| 7.4.3 | Indoor protective decision: authority overrides, exit utility $\text{Cost}(e)=d_e+w_{\text{crowd}}C(e)+R(e)$, flee + peer helping (`yellow` `4 m`/`0.75×`, `red` `3 m` drag `1.2 m/s` to cover `<= 5 m`), seek shelter + classroom door lock + `5 s` hidden reassessment + post-neutralization unlock, fallback milling | [step-civilian-actions](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L2282-L2512), [evaluate-best-exit](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L2661-L2707), [step-seek-shelter](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L2722-L2770) | Implemented | Exact utility equation, weights (`1.5`, `+0.6`), penalties (`+1000`), thresholds (`< 20 m`, `< 25 m`, `> 22 m`), and helping/locking rules. |
| 7.5A–E | Cellular network load (`0.06/tick`, `45 s`, capacity `40`, $p_{\text{connect}} \ge 0.15$), structured (`0.25`) vs vague (`0.08`) 112 calls, follow-up updates (`>= 8 m`, `20 s`), SOS Alarm priority (`10/15/15 s`) vs mis-indexing (`+55 s`, Kronan delayed Fire), deterministic wave travel times (`120/270/180/180/330 s`), `5 s` live 112 relay vs building-only + `±6 m` gunshot triangulation | [update-network-and-sos](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1326-L1405), [spawn-responders](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1410-L1606), [attempt-112-call](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L2224-L2267) | Partial implementation | Exact probabilities, latencies, and travel schedules. `[Spec Gap: SG-01]`, `[Spec Gap: SG-02]`, and `[Spec Gap: SG-12 — Aware "normal"/"sheltering"/"waiting-rescue" civilians out of direct LoS also allowed to place 112 calls so all-civilian-switches-OFF still triggers vague 112 calls per Self-Verification Audit #3]`. |
| 7.6 | Perpetrator reloading (`30` mag, `4 s`), pre-attack approach (`1.4 m/s`), prioritized target selection, ballistics $p_{\text{hit}}=\text{clamp}(0.75 e^{-0.045 d} m_{\text{posture}}, 0.05, 0.85)$, `15 s` phone-triggered door breach, indoor sweep & reversal | [step-perpetrator](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1731-L2012) | Partial implementation | Exact ballistics, posture modifiers, mag/reload, breach timer, and >8 m advance-while-firing rule. `[Spec Gap: SG-07 — Added dist-nav shortest-path BFS and checked-rooms list]` and `[Spec Gap: SG-08 — Fire/EMS posture modifier m_posture when auth-safe-approach-and-security? = true not separately stated; uses 0.55 when safe approach ON and 0.85 when OFF]`. |
| 7.7 | Gunshot wound severity (`25%` fatal, `45%` Red `N(420,90)` `[180,720]`, `30%` Yellow `N(900,180)` `[480,1500]`; 2nd hit fatal), `<C>A` (`0.30/0.10`), `<C>ABCDE` (`0.15/0.05`), hospital stop (`0`), per-tick deterioration & `preventable-death?` | [apply-gunshot-to-civilian](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1944-L2000), [apply-ca-care / apply-full-abcde-care](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3422-L3443), [step-casualty-physiology](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3637-L3650) | Implemented | Exact probabilities, normal distributions, clamps, and deterioration rates. |
| 7.8 | Covered `(4,14)/(4,34)` vs exposed `(4,24)` staging; windshield report (`+5 s`), joint command (`+15 s` vs `+60 s`), blueprints; dynamic Hot/Warm/Cold zoning (`dist-perp-actual > 14`, dynamic reversion, `20 s` post-neutralization Cold transition) | [update-zones-and-command](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L1612-L1725) | Partial implementation | Exact timings, coordinates, and dynamic reversion. `[Spec Gap: SG-05]` and `[Spec Gap: SG-06]`. |
| 7.9 | Police Wave 1/2 roles (`entry`, `corridor-guard`, `cordon`, `ccp-guard`), immediate (`10 s`) vs freeze (`180 s`), pair cohesion (`<= 4 m`, `+0.10` accuracy), hands-empty ID (`2 s` within `5 m`), clearing (`8 m`, `> 10 m` from perp), blueprint speed (`1.0×` vs `0.75×`), breaching (`3 s` vs `12 s`), combat $p_{\text{hit,police}}=\text{clamp}(0.70 e^{-0.04 d}+b_{\text{pair}},0.10,0.85)$ (`50` dmg), post-neutralization `<C>A` care | [step-police](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L2776-L3120) | Partial implementation | Exact combat curve, timers, speeds, and roles. `[Spec Gap: SG-03]`, `[Spec Gap: SG-05 — Officer 4 transitions to corridor-guard at (33,24) when perpetrator is in Corridor Wing and >=60% of Social Area is cleared while Pair 1 is active]`, and `[Spec Gap: SG-10 — Wave 2 entry hold when auth-immediate-police-entry? = false synchronized with Wave 1's 180 s freeze completion]`. |
| 7.10 | Fire 5-unit roles (`cordon-warn`, `breach-support`, `lookout` whistle `16 m`/`25 m`, `warm-extract`); EMS 8-unit roles (`medical-lead` `+10 s`, `warm-extract`, `ccp-care`); Warm vs Cold entry & retreat; triage ON (ignore deceased, Red before Yellow, `15 s` `<C>A`, `30 s` CCP `<C>ABCDE`, prioritized ambulance) vs OFF (nearest + `5 s` wasted on deceased, `45 s` slow care, FIFO ambulance); `4` ambulances (`360 s` round trip) | [step-fire](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3126-L3460), [step-ems](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3466-L3634) | Partial implementation | Exact care durations, triage hierarchy, fleet size, and turnaround. `[Spec Gap: SG-09 — Section 7.10A mentions optional inner temporary cover (tillfälligt skydd) without defining coordinates, distance threshold, or a second-stage shuttle handoff rule; extraction teams carry casualties directly to Outer CCP ccp-patch so no casualty stalls short of Step 2/3]` and `[Spec Gap: SG-13 — Added responder casualty claim reservation and ccp-arrival-tick for deterministic FIFO loading]`. |
| 7.11 | Stopping conditions (`ticks >= max-ticks` OR neutralized + all living injured in hospital + no uninjured non-hidden indoors) | [check-stop-condition?](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3773-L3782) | Implemented | Exact Boolean stopping condition. |

---

### 2.7 Appendix B — NetLogo 7.0.4 Blueprint

| ODD Ref | Blueprint Element | Code Location (`PDV_University_ABM.nlogox`) | Status | Notes |
|---|---|---|---|---|
| App B.1 | `.nlogox` XML 1.0 NetLogo 7.0.4 format, pure built-in primitives, modern `[var] of agent` syntax, zero extensions | Entire file | Implemented | Compiled and executed cleanly on NetLogo 7.0.4. |
| App B.2 | View widget `0..79`, `0..49`, non-wrapping, `patchSize = 9.0` | [view widget](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3903) | Implemented | Fits cleanly on 1080p screens with zero widget overlap. |
| App B.3 | Left Column controls (`setup`, `go`, `step`, map/seed/sliders), Center view + monitors + 4 plots, Right Panel Col 1 (14 `[CIV]`) + Col 2 (9 `[AUTH]`) | [widgets](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3879-L4045) | Implemented | All widgets explicitly placed with non-overlapping `(x, y, width, height)` bounding boxes. |
| App B.4 | Patch color coding (with Hot/Warm tints) and turtle shapes/colors (`person`, `person police`, `person ems`, `x`) | [update-visuals](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L3660-L3767), [turtleShapes](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L4072-L4188) | Implemented | Custom `person police` and `person ems` (with cross) shapes embedded cleanly in `<turtleShapes>`. |
| App B.5 | BehaviorSpace paired map × policy ablation experiment templates | [experiments](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox#L4216-L4322) | Implemented | Includes `Baseline_MapA_vs_MapB` (seeds 1..5) and `Policy_Ablation_Template` (seeds 1..30 across Map A/B and key single-switch ablations). |

---

## 3. Consolidated `[Spec Gap]` Registry (`SG-01`–`SG-13`)

Every item marked **Partial implementation** above corresponds exclusively to one of the 13 minimal structural/operational specification gaps below (no ungrounded domain concepts were invented):

1. **`[Spec Gap: SG-01]`** — Section 7.5E states live 112 relays update `intel-perp-patch` *"unless an officer on scene has direct visual contact within the last `5 s`"*, but Section 2.2D omits a global timestamp for last police visual contact. *(Implemented via `last-police-visual-tick`.)*
2. **`[Spec Gap: SG-02]`** — Section 7.5B specifies follow-up 112 sighting updates when perpetrator moves `>= 8 m` from a civilian's previous report (`20 s` cooldown), but Section 2.4 (`civilians-own`) omits state variables for previous reported patch and follow-up cooldown. *(Implemented via `last-reported-perp-patch` and `followup-112-cooldown`.)*
3. **`[Spec Gap: SG-03]`** — Section 7.9.4 specifies clearing false rumor intel after a `5 s` search upon reaching `intel-perp-patch`, but Section 2.4 (`police-units-own`) omits a search timer variable (and a pointer for the specific locked door being breached). *(Implemented via `rumor-search-timer` and `breaching-door-patch`.)*
4. **`[Spec Gap: SG-04]`** — Sections 7.4.1–7.4.3 specify `95%` vs `35%` compliance with cordons/authority directives and `2–5 m` exterior stop distances when `civ-avoid-crowds? = false`, without specifying per-encounter memory variables (per-tick re-rolling would collapse `35%` to `~99%` within seconds). *(Implemented via `cordon-checked?`, `order-check-cooldown`, and `exterior-stop-dist`.)*
5. **`[Spec Gap: SG-05]`** — Sections 2.3, 7.8.3, and 7.9.1 rely on `corridor-guarded?` and transitioning Wave 2 Police to `"corridor-guard"` *"once Social Area is cleared"*, without giving formal spatial predicates or clearance thresholds. *(Implemented conservatively as police-cleared indoor patches behind advancing police or Social Area patches when Officer 4 holds `(33, 24)` after perpetrator enters Corridor Wing and >= 60% of Social Area is cleared.)*
6. **`[Spec Gap: SG-06]`** — Section 7.8.3 defines outdoor `"cold"` for `distance (patch 10 24) > 8` (no LoS) and `"hot"` for LoS within `25 m`, leaving outdoor patches within `<= 8 m` of Main Entrance `(10, 24)` without direct LoS unspecified. *(Classified as `"warm"` when Warm-Zone extraction is active and perpetrator is `> 14 m` away with an active indoor Warm Zone so extraction teams can traverse the Main Entrance; otherwise `"hot"`.)*
7. **`[Spec Gap: SG-07]`** — Section 7.6.4 instructs the perpetrator to move *"along shortest indoor path"* when investigating a phone ring and to check unlocked classrooms along sweep waypoints, without specifying a perpetrator-target BFS field or visited-room memory. *(Implemented via `dist-nav` BFS and `checked-rooms` list.)*
8. **`[Spec Gap: SG-08]`** — Section 7.6.3 specifies `m_posture = 0.55` for tactical police pairs using cover and `0.85` for exposed responders when `auth-safe-approach-and-security? = false`, without specifying `m_posture` for Fire/EMS caught in LoS when `auth-safe-approach-and-security? = true`. *(Uses `0.55` when `auth-safe-approach-and-security? = true`, `0.85` when `false`.)*
9. **`[Spec Gap: SG-09]`** — Section 7.10A mentions carrying casualties *"to inner temporary cover (`tillfälligt skydd`, if corridor long) or directly to Outer CCP"*, without defining inner-cover coordinates, corridor length threshold, or a second-stage shuttle trigger from inner cover to Outer CCP. *(Extraction teams carry casualties directly to Outer CCP `ccp-patch` along `dist-ccp`.)*
10. **`[Spec Gap: SG-10]`** — Section 7.9.1 specifies a `180 s` freeze hold for Wave 1 (`+120 s` arrival → `+300 s` entry) without specifying whether Wave 2 (`+270 s` arrival) also waits until `+300 s`; Section 7.4.2 states aware outdoor bystanders *"transition to standard fleeing behavior"* without defining an outdoor flee target. *(Wave 2 synchronizes its freeze hold to Wave 1's entry tick; aware outdoor bystanders flee away from the building toward the nearest world edge.)*
11. **`[Spec Gap: SG-11]`** — Section 2.3 precomputes BFS only for exits, CCP, shelter, actual perpetrator, and intel perpetrator, omitting shortest-path routing to arbitrary indoor waypoints (`search-waypoints`, `sweep-waypoints`, injured casualty patches) around Map B's three crooked bends. *(Implemented via cached on-demand 4-neighbor BFS on `dist-nav`.)*
12. **`[Spec Gap: SG-12]`** — Section 7.5B lists `hidden`, `evacuated`, `fleeing`, and `pre-shot` as 112 callers, whereas Section 3 Self-Verification explicitly requires vague 112 calls to still connect when all civilian switches (including `civ-flee?` and `civ-seek-shelter?`) are OFF (leaving civilians in `"normal"`). In addition, post-neutralization unaware bystander behavior is unspecified relative to Stopping Condition 2. *(Aware `"normal"`/`"sheltering"`/`"waiting-rescue"` civilians out of direct LoS may place 112 calls; unaware approaching bystanders stop outside the perimeter after perpetrator neutralization.)*
13. **`[Spec Gap: SG-13]`** — Section 7.10C requires Fire/EMS casualty targeting and FIFO ambulance loading when `auth-triage-and-c-abcde-care? = false`, without declaring a casualty reservation pointer or CCP arrival timestamp. *(Implemented via `claimed-by`, `ccp-arrival-tick` on `civilians`, and `assigned-casualty` on `fire-units`.)*

---

## 4. Self-Verification Check (Executed on NetLogo 7.0.4)

All verification tests below were executed directly against [PDV_University_ABM.nlogox](file:///home/c21tsm/pdv-abm/PDV_University_ABM.nlogox) using the actual **NetLogo 7.0.4** headless engine (`org.nlogo.headless.Main`).

### 4.1 Compilation & Runtime Integrity Audit
- **NetLogo 7.0.4 Compilation:** **PASS** (zero compiler errors, zero warnings, valid `.nlogox` XML, all 8 turtle shapes & 4 plots & 18 monitors valid).
- **Runtime Bugs Caught & Fixed During Live Testing:**
  1. Renamed built-in primitive collisions (`dx`/`dy` → `delta-x`/`delta-y`, `st` → `sp-type`, `ht` → `help-tgt`, `cp` → `cand-edge`).
  2. Fixed turtle-owned variable access inside patch context (`[distance last-reported-perp-patch] of fresh-p` → bound `let prev-rep last-reported-perp-patch` prior to `of`).
  3. Fixed observer-only `ask patches` called from turtle context inside `compute-bfs` (`dist-nav` now resets `all-walkable-patches`).
  4. Fixed NetLogo operator precedence bug on classroom door locking (`civilians-on rdoors with [...]` → `(civilians-on rdoors) with [...]`).
  5. Refined perpetrator threshold entry & `> 8 m` single-shot advance rule (Section 7.6.4) so the perpetrator enters the Social Area and Corridor Wing cleanly rather than stalling on the exterior facade `(10, 24)`.
- **Final 36-Run Zero-Error Verification:** **36 / 36 runs completed with exit code `0`, `0` runtime errors, and `0` `[step]` vs. `ticks` mismatches.**

### 4.2 Map A vs. Map B Spatial Comparability Verification (`Verify_Maps` in NetLogo 7.0.4)

| Spatial Metric | ODD Spec (Map A / Map B) | NetLogo 7.0.4 Output (Map A / Map B) | Check |
|---|---|---|---|
| Big Social Area Walkable | `716` / `716` | `716` / `716` | **EXACT MATCH** |
| Cover Islands | `32` / `32` | `32` / `32` | **EXACT MATCH** |
| Total Indoor Walkable Area | `1502` / `1500` | `1502` / `1500` | **EXACT MATCH** |
| Exits / Doors | `10` / `12` (both) | `10` / `12` (both) | **EXACT MATCH** |
| Classrooms (`room`) | `612` / `490` | `612` / `490` | **EXACT MATCH** |
| Recessed Alcoves (`alcove`) | `0` / `24` | `0` / `24` | **EXACT MATCH** |
| Corridor (incl. 4-patch portal) | `152` / `248` | `152` / `248` | **EXACT MATCH** |
| Portal `(33,24)` → East Exit BFS | `38` / `56` | `38` / `56` | **EXACT MATCH** |
| Mean Indoor Dist. to Nearest Exit | `18.54` / `20.48` | `18.54` / `20.48` | **EXACT MATCH** |
| Unreachable Indoor Patches | `0` / `0` | `0` / `0` | **EXACT MATCH** |

### 4.3 Seeding & Reproducibility Verification (`Verify_Seed_Repro` & `TestRandSeed`)
- **`use-fixed-seed? = true`, `seed-value = 42`:** Repeated runs on Map A (Runs 1 & 2) and Map B (Runs 3 & 4) produced **100% bitwise identical** outputs across all 15 tracked metrics (`ticks`, `count-deceased`, `count-preventable-deaths`, `count-injured-survived`, `count-uninjured-evacuated`, `count-responder-casualties`, `time-to-first-112`, `time-to-neutralization`, `mean-time-to-ca`, `mean-time-to-hospital`, `calls-112-drop-rate`, `phone-compromise-events`, `bystanders-turned-away`, `total-shots-fired`).
- **`use-fixed-seed? = false`:** Two consecutive runs drew distinct `new-seed` values stored in `active-seed` (`81213299` and `-1242125894`).

### 4.4 Pattern-Oriented & Extreme Switch Non-Deadlock Verification (`Verify_Patterns_And_Extremes`, `seed = 42`)

| Scenario | Map | Ticks | Neutralized (`t_neut`) | Deceased (`Prev.`) | Hosp. | Evac. | Resp. Cas. | Mean `<C>A` (s) | 112 Drop | Phone Comp. | Byst. Turned |
|---|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Baseline All-ON | A | 347 | `true` (`162 s`) | `12` (`0`) | 4 | 104 | 0 | 113.5 | 0.000 | 0 | 21 |
| Baseline All-ON | B | 594 | `true` (`182 s`) | `13` (`0`) | 5 | 102 | 0 | 163.4 | 0.000 | 0 | 19 |
| `auth-immediate-police-entry? = false` | A | 358 | `true` (`354 s`) | `14` (`0`) | 2 | 104 | 0 | 176.5 | 0.000 | 0 | 23 |
| `auth-immediate-police-entry? = false` | B | 707 | `true` (`371 s`) | `11` (`0`) | 7 | 102 | 0 | 153.6 | 0.000 | 0 | 18 |
| `auth-relay-live-112-updates? = false` | A | 170 | `true` (`166 s`) | `16` (`0`) | 0 | 104 | 0 | 0.0 | 0.000 | 0 | 18 |
| `auth-relay-live-112-updates? = false` | B | 347 | `true` (`267 s`) | `14` (`0`) | 3 | 104 | 0 | 209.7 | 0.000 | 0 | 19 |
| `auth-warm-zone-joint-extraction? = false` | A | 1200 | `true` (`162 s`) | `13` (`1`) | 2 | 104 | 0 | 113.5 | 0.000 | 0 | 21 |
| `auth-warm-zone-joint-extraction? = false` | B | 594 | `true` (`182 s`) | `13` (`0`) | 5 | 102 | 0 | 164.0 | 0.000 | 0 | 19 |
| `auth-triage-and-c-abcde-care? = false` | A | 361 | `true` (`162 s`) | `12` (`0`) | 4 | 104 | 0 | 118.0 | 0.000 | 0 | 21 |
| `auth-triage-and-c-abcde-care? = false` | B | 603 | `true` (`182 s`) | `13` (`0`) | 5 | 102 | 0 | 186.2 | 0.000 | 0 | 19 |
| `civ-avoid-network-overload? = false` | A | 234 | `true` (`177 s`) | `20` (`0`) | 1 | 99 | 0 | 226.0 | 0.604 | 0 | 20 |
| `civ-avoid-network-overload? = false` | B | 235 | `true` (`204 s`) | `13` (`0`) | 2 | 105 | 0 | 208.5 | 0.633 | 0 | 21 |
| `civ-silence-phones? = false` | A | 332 | `true` (`162 s`) | `17` (`0`) | 1 | 103 | 0 | 45.0 | 0.000 | **3** | 17 |
| `civ-silence-phones? = false` | B | 722 | `true` (`185 s`) | `13` (`0`) | 8 | 101 | 0 | 90.5 | 0.000 | **2** | 19 |
| **All 14 Civilian Switches OFF** | A | 1200 | `true` (`152 s`) | `26` (`0`) | 12 | 18 | 0 | 173.5 | 0.633 | 0 | 8 |
| **All 14 Civilian Switches OFF** | B | 1200 | `true` (`152 s`) | `19` (`1`) | 12 | 17 | 0 | 198.3 | 0.624 | 0 | 9 |
| **All 9 Authority Switches OFF** | A | 356 | `true` (`352 s`) | `14` (`0`) | 0 | 106 | 0 | 0.0 | 0.000 | 0 | 0 |
| **All 9 Authority Switches OFF** | B | 606 | `true` (`369 s`) | `13` (`0`) | 5 | 104 | 0 | 248.6 | 0.000 | 0 | 0 |
| **All 23 Policy Switches OFF** | A | 1200 | `true` (`328 s`) | `78` (`11`) | 12 | 22 | **2** | 260.9 | 0.648 | 0 | 0 |
| **All 23 Policy Switches OFF** | B | 1200 | `true` (`199 s`) | `47` (`5`) | 12 | 11 | 0 | 295.2 | 0.597 | 0 | 0 |

### 4.5 Built-in Multi-Seed Experiment (`Baseline_MapA_vs_MapB`, seeds `1..5`)
- **Map A (seeds 1–5):** All 5 runs terminated cleanly at `261–347 s` (`t112 = -3 s`, `t_neut = 161–193 s`, `deceased = 10–20`, `preventable = 0`, `uninjured evacuated = 97–110`, `bystanders turned away = 18–25`).
- **Map B (seeds 1–5):** All 5 runs terminated cleanly at `263–347 s` (`t112 = -3 s`, `t_neut = 146–277 s`, `deceased = 10–21`, `preventable = 0`, `uninjured evacuated = 96–109`, `bystanders turned away = 13–25`).
- **Overall Verification Verdict:** **PASS** — Executable on NetLogo 7.0.4, reproducible via PRNG seeding, zero missing ODD elements, all 13 minor `[Spec Gap]` items explicitly documented, and all 7 ODD patterns + extreme non-deadlock scenarios verified computationally.

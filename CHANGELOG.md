# Changelog

## 0.4.2 — 2026-12-19

- Verified on Foundry v14 (14.369): every compendium entry loads there. Foundry v13 still works. No content
  changes.

## 0.4.1 — 2026-11-15

### Fixed
- **Launchers use SR2's skills** (core p.75): the ArmTech MGL-12 and Mini-6 grenade launchers use Firearms; the M79B1
  LAW, Arbelast II MAW, Great Dragon ATGM, Ballista launcher and M-12 mortar use Gunnery. They used a "Launch Weapons"
  skill that SR2 doesn't have (sr2e 0.158.0 removes it and migrates launchers already in a world).

## 0.4.0 — 2026-11-15

Requires sr2e 0.156.0 (citations).

### Added
- **Citations**: every catalog item (and vehicle) records the page it's printed on (`system.citation`), shown as a badge on its sheet (needs sr2e 0.156.0+). `npm run validate` now fails an entry without one.

## 0.3.0 — 2026-11-15

### Added
- The Ballista Mk I rocket and Mk II/Mk III missiles carry their guidance data (kind, Intelligence) for Rigger 2
  gunnery, and the laser, microwave and radar designators their identity for indirect fire (sr2e 0.154.0, Part 4b).

## 0.2.3 — 2026-11-11

### Fixed
- **Vehicle stats audit** (system docs/VEHICLE-AUDIT.md): Titan Transport Body 5 / Armor 12; Striker autopilot 2;
  Speed is the cruising speed (it held the maximum); off-road Handling on the ground vehicles; drones' cargo no longer
  holds their Store size; autopilot in Autonav on crewed vehicles.

## 0.2.2 — 2026-11-07

### Fixed
- **Ablative vehicle armor adds 2 × its level to Armor** (at most the vehicle's Body, p.72); the sheet used to add
  just the level.
- These products are bought in ¥ and fitted to a built vehicle, so the SR2E Vehicle Workshop (system 0.143.0) no
  longer offers them as free design options.

## 0.2.1 — 2026-10-16

### Fixed — two weapon stats didn't match the book
Every weapon was checked against its catalog page and the Weapon Range Table (p.87).
- **Barret Model 121 Heavy Sniper Rifle:** Street Index is **5**, not 4 (p.35).
- **Cougar Fine Blade (Long):** Concealability is **5**, not 6 (p.55).

Copies already in a world are fixed when it loads with SR2E 0.104.3 or later (unless
you changed that stat).

## 0.2.0 — 2026-07-26

### Added
- **Art for every item in the module.** All 89 documents were sharing Foundry's
  stock icons; each now has its own artwork. The 81 items (weapons, gear, ammo,
  armor, vehicle mods) get 256×256 icons, and the 8 vehicles and drones get
  1024×1024 **top-down tokens with transparent backgrounds**, so a Steel Lynx or
  Striker reads properly on a battle map instead of as a picture on a square.
  Vehicle tokens keep rotation unlocked, and the art is drawn nose-up so they
  swing to face the way they're driving.

## 0.1.1

Packaging only — no content change. Cut the first published GitHub release with an
idempotent release workflow, untracked the `packs/` LevelDB build (rebuilt in CI),
and moved the CI actions off the deprecated Node 20.

## 0.1.0

First release. The complete *Fields of Fire* (FASA 7114) **Field Pack** (book
p.26–72) as SR2E compendia — **89 items across 6 packs**, every value verified
against the page renders.

| Pack | Count |
|---|---|
| `ff-weapons` | 24 |
| `ff-ammo` | 21 |
| `ff-armor` | 7 |
| `ff-gear` | 22 |
| `ff-vehicles` | 8 |
| `ff-vehicle-mods` | 7 |

Firearm ranges use the FF Weapon Range Table (book p.87). Vehicle "B/A" =
Body/Armor. Only the narrative (p.5–24) and Rules (p.73–86) sections are
intentionally out of scope.

## 0.0.1 (development history)

### Firearms (`ff-weapons`, 13)
- All Field Pack firearms (book p.26-38): Walther PB-120, Hammerli Model 610s,
  Savalette Guardian, Ingram Warrior-10, Colt Cobra TZ-110, Ingram SuperMach
  100, Colt M-23 Assault Rifle, Ares Alpha Combat Gun, Ares HV Assault Rifle,
  Barret Model 121 Heavy Sniper Rifle, Remington 990 Shotgun, Franchi SPAS-22,
  Ares HV MP-LMG. Stat lines zoom-verified (e.g. Ingram Warrior-10 SI is .9, a
  decimal). Smartlink/recoil-reduction features noted per weapon.

- Scaffolded the `sr2e-fields-of-fire` content module: `module.json` requiring
  the `sr2e` system (≥ 0.9.0); packs for weapons, ammo, armor, gear, vehicles,
  and vehicle mods; pack-build/validate tooling; release workflow. Packs are
  committed (not gitignored). See `docs/archive/plans/PLAN.md`.

# CLAUDE.md — MD Climate Submod

This file documents the codebase structure, scripting conventions, and development workflow for AI assistants working on this repository.

## What This Project Is

**MD Climate** is a Hearts of Iron IV submod for [Millennium Dawn: A Modern Day Mod](https://steamcommunity.com/workshop/filedetails/?id=703972740). It adds a global-warming simulation: fossil powerplants raise temperature and CO₂ each month, escalating economic/demographic penalties on every country, and biasing AI construction toward renewables as warming rises.

- **Game**: HOI4 `1.17.*`
- **Hard dependency**: Millennium Dawn (reads MD building types; overrides MD AI scoring functions)
- **Load order**: all files are `zz_`-prefixed so they sort after MD's `99_*` files alphabetically
- **Mod version**: `0.1.0` (`descriptor.mod`)

---

## Repository Layout

```
md_climate/
├── CLAUDE.md                                    ← this file
├── README.md                                    ← player-facing documentation
├── descriptor.mod                               ← HOI4 mod metadata
├── common/
│   ├── decisions/
│   │   ├── categories/zz_climate_category.txt  ← "Climate" decisions tab
│   │   └── zz_climate_decisions.txt            ← read-only status panel decision
│   ├── dynamic_modifiers/
│   │   └── zz_climate_dyn_modifiers.txt        ← climate_change_effects modifier
│   ├── on_actions/
│   │   └── zz_climate_on_actions.txt           ← core simulation tick (on_startup + on_monthly)
│   ├── scripted_effects/
│   │   └── zz_climate_effects.txt              ← MD AI scoring function overrides
│   ├── scripted_guis/
│   │   └── zz_climate_scripted_gui.txt         ← topbar widget registration
│   └── scripted_triggers/
│       └── zz_climate_triggers.txt             ← GDP-tier and late-stage helpers
├── interface/
│   └── md_climate.gui                          ← topbar widget layout
└── localisation/english/
    └── climate_l_english.yml                   ← all English UI text
```

---

## Global State Variables

All persistent state lives in `global.*` variables initialised by `on_startup`:

| Variable | Initial | Meaning |
|---|---|---|
| `global.global_warming` | `0.8` | Temperature anomaly in °C |
| `global.climate_co2_ppm` | `420` | Atmospheric CO₂ in ppm |
| `global.world_fossil_total` | `0` | World fossil plant level sum (reset each month) |
| `global.warming_factory_penalty` | `0` | Pre-computed modifier value fed to dynamic modifier |
| `global.warming_consumer_penalty` | `0` | Pre-computed modifier value |
| `global.warming_pp_penalty` | `0` | Pre-computed modifier value |
| `global.warming_pop_penalty` | `0` | Pre-computed modifier value |
| `global.warming_renewable_bonus` | `0` | AI score bonus for renewables |
| `global.warming_fossil_penalty` | `0` | AI score penalty for fossil plants |

Per-country variables (set on every country at startup and `on_new_country`):

| Variable | Meaning |
|---|---|
| `fossil_count` | Sum of `fossil_powerplant` building levels across owned states |
| `nuclear_count` | Sum of `nuclear_reactor` levels |
| `renewable_count` | Sum of `synthetic_refinery` + `dam` + `dam_mountain` levels |
| `country_emissions_rate` | Display-only: m°C/year contribution (cosmetic, not used in global rate) |

The system is gated behind `has_global_flag = climate_system_active` (set in `on_startup`).

---

## Core Simulation Flow (`on_monthly`)

1. **Reset** `global.world_fossil_total = 0`.
2. **Per-country loop** — count building levels into `fossil_count`, `nuclear_count`, `renewable_count`; accumulate into `global.world_fossil_total`; compute `country_emissions_rate` for the tooltip.
3. **Warming increment** — `global.world_fossil_total × 4e-8 °C/month` (split as two multipliers: `× 0.0001 × 0.0004`).
4. **CO₂ increment** — `global.world_fossil_total × 2e-6 ppm/month` (split as `× 0.0001 × 0.02`).
5. **Penalty recomputation** — each `global.warming_*_penalty/bonus` variable is rebuilt from `global.global_warming` using the pattern: copy → subtract threshold → clamp `[0, 5]` → multiply by slope.
6. The `climate_change_effects` dynamic modifier reads the pre-computed penalty globals directly — no per-frame calculation needed in the modifier itself.

---

## Penalty Table

| Modifier applied to all countries | Activates above | Slope (per °C above threshold) | Max (at +5°C above threshold) |
|---|---|---|---|
| `production_factory_max_efficiency_factor` | +1.5°C | −0.05 | −25% |
| `consumer_goods_factor` | +1.5°C | +0.03 | +15% |
| `political_power_factor` | +2.0°C | −0.05 | −25% |
| `monthly_population` | +2.0°C | −0.04 | −20% |

AI scoring bias (activates above +1.0°C, max at +6.0°C):

| Bias | Slope | Max |
|---|---|---|
| Renewable score bonus | +30/°C | +150 |
| Fossil score penalty | +30/°C | −150 |

---

## HOI4 Scripting Constraints — Critical Conventions

These are non-obvious engine limitations. Violating them silently breaks the simulation.

### 1. Decimal precision truncation
The HOI4 script parser silently truncates literals past ~5 significant decimal digits. `0.00000004` is read as `0.00004`. Any multiplier smaller than `~1e-5` **must** be expressed as a product of two safe factors:
```
# Correct: 4e-8 as two factors
multiply_temp_variable = { tmp = 0.0001 }
multiply_temp_variable = { tmp = 0.0004 }

# WRONG: silently becomes 0.00004
multiply_temp_variable = { tmp = 0.00000004 }
```
Do not collapse the two-literal pattern back into one value when tuning rates.

### 2. Per-country precision floor
At per-country granularity, `fossil_count × 4e-8` for a small nation yields values below the engine's variable storage precision (a 5-plant country → `2e-7`, rounds to 0). The fix is to **sum all countries first into `global.world_fossil_total`** and then multiply once on the large integer. Never restructure to multiply inside the per-country loop.

### 3. `on_startup` fires only for new campaigns
Save-loads do not re-run `on_startup`. After a substantive update to initial values or variable names, players must start a fresh campaign — upgrading a mid-campaign save from an older version leaves globals in an inconsistent state.

### 4. File load order via `zz_` prefix
All files use `zz_` prefix so they load after Millennium Dawn's `99_*` AI files alphabetically. This is how `zz_climate_effects.txt` overrides `AI_get_renewable_energy_score` and `AI_get_fossil_powerplant_score` — the later definition wins. Preserve this prefix on any new files.

### 5. AI override pattern in `zz_climate_effects.txt`
The two scripted effects (`AI_get_renewable_energy_score`, `AI_get_fossil_powerplant_score`) are full copies of MD's originals with a single climate line injected. When MD updates its AI scoring bodies, these copies need to be re-synced manually. The injection points are clearly marked:
```
# Climate submod: warming bonus
add_to_temp_variable = { v1 = global.warming_renewable_bonus }
```
```
# Climate submod: warming penalty
subtract_from_temp_variable = { v1 = global.warming_fossil_penalty }
```

---

## Scripted Triggers

Defined in `zz_climate_triggers.txt`. These use MD's `gdp_per_capita` variable.

| Trigger | Condition |
|---|---|
| `climate_is_developed` | `gdp_per_capita > 30` |
| `climate_is_emerging` | `gdp_per_capita` between 7 and 30 |
| `climate_is_developing` | `gdp_per_capita < 7.001` |
| `climate_late_stage` | date > 2030 OR warming > 2.0°C |

These are available for use in decisions, events, or future additions without requiring the GDP variable directly.

---

## Localisation Conventions

- Single file: `localisation/english/climate_l_english.yml` with BOM (`﻿ l_english:`).
- Variable interpolation uses HOI4 format syntax: `[?variable_name|format]`.
  - `|.2` = two decimal places, `|.1` = one decimal place, `|0` = integer, `|%+.1` = percentage with sign.
- Color codes: `§Y...§!` yellow, `§R...§!` red, `§G...§!` green.
- Tooltip keys follow the pattern `CLIMATE_TOPBAR_TOOLTIP` (immediate) and `CLIMATE_TOPBAR_TOOLTIP_DELAYED` (shown after hover delay).
- No other languages are defined; do not create partial translation files.

---

## UI / Interface

- **Topbar widget** (`interface/md_climate.gui`): a `containerWindowType` named `climate_topbar_container` positioned at `x=1300, y=4`. Displays `+[?global.global_warming|.2]°C`. This is enabled by the scripted GUI `climate_topbar` in `zz_climate_scripted_gui.txt`.
- **Decisions panel**: `climate_status_view` is a permanently-unavailable decision (UI panel only) that shows full stats via its description tooltip. The `climate_category` category shows the current warming/CO₂ in its title string, making it a live readout in the decisions tab.

---

## Tuning Parameters

All balance lives in `common/on_actions/zz_climate_on_actions.txt`.

### Warming and CO₂ rates
Change the **second** multiplier in each pair (the first `0.0001` keeps intermediate values above the precision floor):

```
# Warming rate: currently Σfossil × 4e-8 °C/month
multiply_temp_variable = { tmp_warming = 0.0001 }
multiply_temp_variable = { tmp_warming = 0.0004 }  ← adjust this

# CO₂ rate: currently Σfossil × 2e-6 ppm/month
multiply_temp_variable = { tmp_co2 = 0.0001 }
multiply_temp_variable = { tmp_co2 = 0.02 }        ← adjust this
```

### Penalty thresholds and slopes
Each penalty follows this pattern — threshold is the `subtract_from_variable` value, slope is the `multiply_variable` value:

```
set_variable = { global.warming_factory_penalty = global.global_warming }
subtract_from_variable = { global.warming_factory_penalty = 1.5 }  ← threshold
clamp_variable = { var = global.warming_factory_penalty min = 0 max = 5 }
multiply_variable = { global.warming_factory_penalty = -0.05 }     ← slope
```

---

## Known Design Choices and Intentional Omissions

- **No CO₂ sink**: CO₂ grows monotonically. To add natural absorption, subtract a constant after the CO₂ `add_to_variable` and clamp at a floor (e.g. 280 ppm preindustrial).
- **No emission offsets**: Nuclear/renewables do not reduce a country's fossil contribution; they only feed the AI bias. To add offsets, subtract `nuclear_count`/`renewable_count` from `fossil_count` before adding to `global.world_fossil_total` (clamp at 0).
- **`country_emissions_rate` is cosmetic**: Expressed in m°C/year for readability in the tooltip. It has no effect on the global warming rate.
- **`on_new_country` hook**: New countries formed mid-game get variables initialised and `climate_change_effects` applied, but they do not backfill building counts until the next `on_monthly` tick.

---

## Development Workflow

This is a HOI4 mod — there is no build system, compiler, or test runner. "Development" means editing text files and testing in-game.

### Making changes
1. Edit the relevant `.txt`, `.gui`, or `.yml` file.
2. Test in HOI4 via the console (`tdebug`, `observe` mode) or by checking in-game values with `debug_variable`.
3. For scripted variable changes, verify values with `scripted_gui` or the console command `set_variable` on a test save.
4. Commit with a descriptive message; push to the feature branch.

### Adding a new effect
- Define new `global.*` variables in `on_startup` and reset/recompute them in `on_monthly`.
- Add the modifier value to `climate_change_effects` in `zz_climate_dyn_modifiers.txt`.
- Add localisation keys to `climate_l_english.yml`.
- Update `climate_status_view_desc` in the localisation file so players can see the new effect in the decisions panel.

### Adding a new scripted trigger
- Add to `zz_climate_triggers.txt`.
- The trigger is then usable anywhere in the mod without importing.

### Syncing MD AI overrides after a Millennium Dawn update
- Compare `zz_climate_effects.txt` bodies against the updated MD source files.
- Re-copy the updated bodies and re-inject the two climate lines at the same logical position (after the energy-balance scoring, before the `AI_best_score` check).

---

## What Not to Do

- Do not add `subtract_from_variable` for CO₂ without also clamping at a sensible floor — unclamped values can go negative.
- Do not multiply inside the per-country loop — precision loss will zero out small-country contributions.
- Do not use single-literal tiny decimals (< `1e-5`) — split into two multipliers.
- Do not remove the `zz_` prefix from any file — it breaks load order against MD.
- Do not add features or abstractions not requested; this mod is intentionally minimal.
- Do not create partial localisation files for other languages — incomplete translations show raw keys in-game.

# MD Climate Submod

A climate-change mechanic for [Millennium Dawn: A Modern Day Mod](https://steamcommunity.com/workshop/filedetails/?id=703972740) on Hearts of Iron IV. Tracks global warming and atmospheric CO₂ driven by the worldwide count of fossil-fuel powerplants, applies escalating penalties to industry and population, and biases AI investment toward renewables as warming rises.

Topbar widget shows the current temperature anomaly; click the *Climate* decisions category for a full breakdown of your country's contribution and the active modifiers.

## Compatibility

- **Game**: Hearts of Iron IV `1.17.*`
- **Required**: Millennium Dawn — the mod reads MD's building types (`fossil_powerplant`, `synthetic_refinery`, `dam`, `dam_mountain`, `nuclear_reactor`) and overrides MD's AI investment scoring functions.
- **Load order**: place after Millennium Dawn. All filenames are `zz_`-prefixed so they win alphabetical-load tie-breaks against MD's `99_*` AI files.

## How it works

Two global state variables drive everything:

- `global.global_warming` — temperature anomaly in °C, starts at `0.8`
- `global.climate_co2_ppm` — atmospheric CO₂ in ppm, starts at `420`

Each game month, every country's `fossil_powerplant` levels are summed into `global.world_fossil_total`, and a small fraction of that sum is added to both variables. Nuclear and renewables (synthetic refineries, dams) are counted but **do not offset emissions** — they only feed the AI bias system.

### Penalties

`climate_change_effects` is a dynamic modifier applied to every country. Each component activates above its own threshold and caps at +5°C past that threshold:

| Modifier | Activates above | Max effect | Reached at |
|---|---|---|---|
| `production_factory_max_efficiency_factor` | +1.5°C | −25% | +6.5°C |
| `consumer_goods_factor` | +1.5°C | +15% | +6.5°C |
| `political_power_factor` | +2.0°C | −25% | +7.0°C |
| `monthly_population` | +2.0°C | −20% | +7.0°C |

### AI investment bias

The mod replaces MD's `AI_get_renewable_energy_score` and `AI_get_fossil_powerplant_score`. Above +1.0°C, renewables get an increasing score bonus and fossil plants get a matching score penalty, so the AI gradually shifts construction priorities as the planet warms.

## Pacing

At a representative MD-2000 start (~325k worldwide `fossil_powerplant` levels):

| Time | Warming | CO₂ |
|---|---|---|
| Game start | +0.80°C | 420 ppm |
| +1 year | ~+0.96°C | ~428 ppm |
| +10 years | ~+2.4°C | ~498 ppm |
| +30 years | ~+5.5°C | ~655 ppm |

Pacing scales linearly with the worldwide fossil count, so a renewable-heavy world warms slower.

## File layout

```
md_climate/
├── descriptor.mod
├── common/
│   ├── decisions/
│   │   ├── categories/zz_climate_category.txt
│   │   └── zz_climate_decisions.txt        # Status-view "decision" (read-only panel)
│   ├── dynamic_modifiers/
│   │   └── zz_climate_dyn_modifiers.txt    # climate_change_effects modifier
│   ├── on_actions/
│   │   └── zz_climate_on_actions.txt       # on_startup + on_monthly tick (core logic)
│   ├── scripted_effects/
│   │   └── zz_climate_effects.txt          # MD AI scoring overrides
│   ├── scripted_guis/
│   │   └── zz_climate_scripted_gui.txt     # Topbar enable
│   └── scripted_triggers/
│       └── zz_climate_triggers.txt         # gdp_per_capita helpers
├── interface/
│   └── md_climate.gui                      # Topbar widget
└── localisation/english/
    └── climate_l_english.yml               # All English text
```

## Tuning

Almost all balance lives in [common/on_actions/zz_climate_on_actions.txt](common/on_actions/zz_climate_on_actions.txt) under `on_monthly`. The two rates are:

```
# Warming: Σfossil × 0.0001 × 0.0004 = Σfossil × 4e-8 °C/month
multiply_temp_variable = { tmp_warming = 0.0001 }
multiply_temp_variable = { tmp_warming = 0.0004 }   # raise/lower for faster/slower warming

# CO2: Σfossil × 0.0001 × 0.02 = Σfossil × 2e-6 ppm/month
multiply_temp_variable = { tmp_co2 = 0.0001 }
multiply_temp_variable = { tmp_co2 = 0.02 }         # raise/lower independently of temp
```

Penalty thresholds and slopes are the `set_variable` / `subtract_from_variable` / `clamp_variable` / `multiply_variable` blocks for each `global.warming_*_penalty` / `_bonus` further down the same `on_monthly` effect. The pattern is: copy `global_warming` → subtract threshold → clamp to `[0, 5]` → multiply by per-degree slope.

### Why are the multipliers split into two literals?

The HOI4 script parser truncates literal numbers past ~5 decimal places (`0.00000004` is silently read as `0.00004`). Small multipliers like `4e-8` therefore have to be expressed as two factors, each within safe precision. Keep this pattern when re-tuning — don't compress it back into a single tiny literal.

### Why is the world fossil sum accumulated before multiplying?

At per-country scale, `fossil_count × 4e-8` produces values below the engine's variable-storage precision (a 5-plant country yields `2e-7`, which rounds to 0 before it can be added to a global). Summing `fossil_count` across all countries first into `global.world_fossil_total` keeps the intermediate large enough that one-time multiplication preserves precision.

### Why is the per-country tooltip value in m°C/year?

`country_emissions_rate` is purely cosmetic — it feeds the *Energy & Climate Status* tooltip, not the world rate. Per-country emissions in °C/month are too small to display sensibly (a 31-plant country would read `0.0000°C/month`), so the variable is scaled up to milli-degrees per year for readability. The actual global rate uses the integer fossil sum and is unaffected by this scaling.

## Known design choices

- **No CO₂ sink.** CO₂ grows monotonically while fossil plants exist; there is no natural absorption term. To add one, append `subtract_from_variable = { global.climate_co2_ppm = X }` after the CO₂ `add_to_variable` line and clamp on a sensible floor (e.g. 280 ppm preindustrial).
- **No emission offsets.** Nuclear and renewables don't reduce a country's contribution; they exist only for the AI bias. To make them offset, subtract `nuclear_count` and/or `renewable_count` from `fossil_count` before adding to `global.world_fossil_total` (clamp at 0).
- **`on_startup` only fires for new campaigns.** Save-loads do not re-run initialisation, so upgrading a mid-campaign save from an earlier broken version of this submod can leave globals at wrong values. Start a fresh campaign after a substantive update.

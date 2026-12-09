# Fronius GEN24 – EPEX Spot & Solar Battery Strategy (Home Assistant Blueprint)

Price- and forecast-aware battery control for **Fronius Symo/Primo GEN24** with a **BYD / Fronius Reserva** battery, driven by **EPEX spot prices** (aWATTar, Tibber, etc.) and **Solcast**.

Built and refined over half a year on a real 12 kW GEN24 + 15.8 kWh Reserva system with a 4 kW export limit in Austria.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FFederbein0815%2Fha-epex-fronius-battery%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ffronius_epex_battery_strategy.yaml)

## What it does

One automation, re-evaluated every minute. First matching zone wins:

| Zone | When | What happens |
|---|---|---|
| 1 | Price below your grid-charge threshold (optional) | PV curtailed, battery charged **from the grid** – you get paid to consume |
| 2 | Price negative | No feed-in. Battery absorbs PV; when full, PV is throttled to house load |
| 3 | Battery critical | Discharging blocked (with hysteresis), PV may still charge |
| 4 | Price below daily average + PV surplus | **Battery first** – unless Solcast says it fills up anyway from surplus above the export cap |
| 5 | PV surplus | **Export first** up to your export limit, battery takes the rest |
| – | Otherwise | Normal self-consumption |

### The two problems it actually solves

1. **Curtailment deadlock with export limits.** If you calculate the battery charge limit from *measured* PV, you measure already-throttled PV – the inverter locks itself at load + export limit and throws away production. On my system that was up to **45 kWh/day** on sunny days. This blueprint uses the Solcast estimate as the unthrottled reference whenever export sits at the cap, and caps Solcast to measured PV + margin otherwise (so cloudy-day forecast errors don't steal export).
2. **Selling cheap at noon, buying expensive at night.** Exporting at below-average prices only to buy back in the evening makes no sense. Zone 4 charges the battery first in cheap hours – but only when the forecast says the battery would *not* fill up anyway, so you don't end up full at 1 pm and curtailing all afternoon.

## Requirements

- [Fronius Modbus](https://github.com/redpomodoro/fronius_modbus) custom integration (storage control mode, PV charge limit, grid charge power entities)
- Home Assistant **Modbus** hub pointing to the GEN24 (inverter set to SunSpec **"int + SF"**), used for registers 40232/40236 (production limit)
- [EPEX Spot](https://github.com/mampfes/ha_epex_spot) integration (current price + daily average)
- [Solcast PV Forecast](https://github.com/BJReplay/ha-solcast-solar)
- In the inverter web UI: Modbus control enabled, and Modbus given priority over IO control / dynamic power reduction in the DNO editor – otherwise the inverter ignores the commands

> ⚠️ This writes to your inverter via Modbus. Test with the automation's trace view, start with grid charging disabled, and keep an eye on it for the first days. No warranty.

## Setup

1. Import the blueprint (button above).
2. Create an automation from it and select your sensors.
3. Set your export limit, battery capacity and inverter nominal power under *Strategy settings*.
4. Check the trace after a few minutes: the zone that ran is shown in the `choose` step.

## Thresholds and price units

The grid-charge threshold uses the same unit as your price sensor – `-0.05` for €/kWh (EPEX Spot default), `-5` for ct/kWh. If your sensor contains gross prices including grid fees and taxes (like aWATTar in Austria), "below the grid-charge threshold" means every kWh you draw is actually *paid* to you – set the threshold accordingly.

## Roadmap / extended version

Running on my own system, not yet in this blueprint:

- Winter grid charging in the N cheapest hours of the next 18 h, with margin check (efficiency + battery wear)
- Peak-power tariff (Leistungstarif) monitoring and load shedding
- Dynamic charge target with night buffer, afternoon full-charge deadline
- Energy dashboard

If you want these, open an issue – or ⭐ the repo so I know it's worth packaging.

## Support

Questions, bugs, ideas → GitHub Issues.
Need it set up on your system? → [sl-itsolutions.com](https://sl-itsolutions.com)

## License

MIT

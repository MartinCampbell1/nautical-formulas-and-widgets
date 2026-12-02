# Nautical Formulas & Free NOAA Tide Embed Widgets

Open reference of practical recreational boating equations and lightweight, zero-tracking embeddable widgets maintained by [BoatCalculators.com](https://boatcalculators.com/).

## Core Nautical Formulas

| Calculation | Formula | Free Interactive Tool |
|---|---|---|
| Over-Water Sea Distance | Coastline-avoiding nautical mileage (`1 NM = 1.15078 mi`) | [Sea Distance Calculator](https://boatcalculators.com/sea-distance-calculator/) |
| Boat Travel Time | `Hours = Distance (NM) / Speed (knots)` | [Boat Travel Time Calculator](https://boatcalculators.com/boat-travel-time-calculator/) |
| Trip Fuel Consumption | `Gallons = (Distance / Speed) × GPH` (+ reserve) | [Boat Fuel Calculator](https://boatcalculators.com/boat-fuel-calculator/) |
| Port-to-Port Distance | Sea-lane distance and ETA between ports | [Port-to-Port Distance Calculator](https://boatcalculators.com/port-to-port-distance-calculator/) |
| Hull Speed | `V (knots) = 1.34 × sqrt(LWL in ft)` | [Hull Speed Calculator](https://boatcalculators.com/hull-speed-calculator/) |
| Anchor Scope | `Rode = (Depth + Bow Height) × Scope` | [Anchor Scope Calculator](https://boatcalculators.com/anchor-scope-calculator/) |
| Rule of Twelfths | `1/12, 2/12, 3/12, 3/12, 2/12, 1/12` per hour | [Tide Calculator](https://boatcalculators.com/tide-calculator/) |

## Free Ad-Free NOAA Tide Widget (`<iframe>`)

Embed live NOAA CO-OPS high/low predictions on any marina, yacht club, or fishing website (zero cookies, zero ads, zero tracking):

```html
<iframe src="https://boatcalculators.com/embed/tides/?place=charleston-sc"
  title="Charleston, SC tide times" width="100%" height="300"
  style="border:0;max-width:420px" loading="lazy"></iframe>
<p style="font-size:13px"><a href="https://boatcalculators.com/tides/charleston-sc/">Tide times by BoatCalculators</a></p>
```

Live harbor widget builder: [boatcalculators.com/embed/tides/](https://boatcalculators.com/embed/tides/) · Full US tide charts directory: [boatcalculators.com/tides/](https://boatcalculators.com/tides/).

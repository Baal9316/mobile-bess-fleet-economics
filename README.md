# Mobile BESS — Fleet Economics Decision-Support Prototype

An interactive model of the economics of a single mobile battery energy storage unit redeployed across multiple grid applications over its life, versus the same unit parked at one site.

**Built by:** Bashar Alallawi — MS Business Analytics, CU Boulder
**For:** Power Edison (portfolio demonstration — not affiliated with or endorsed by Power Edison)

## What it does

- Configure a mobile BESS unit (Power, Energy, chemistry, cooling) and global economics (capex, O&M, mobilization cost, discount rate, horizon)
- Build a deployment schedule from an 8-application library: data-center energization bridge, T&D deferral, EV fast-charging hub, seasonal peak capacity, renewables firming, FEMA response, C&I demand-charge reduction, community resilience
- Auto-optimize: exact dynamic programming over the library finds the NPV-maximizing deployment sequence (move costs included, overlaps eliminated)
- Compare mobile vs stationary NPV, IRR, payback, earning days, revenue mix

## Model honesty

Every rent, capex, O&M and mobilization figure is an editable, labeled assumption — replace with market numbers before quoting. Overlapping deployments void revenue on conflicted months; seasonal applications pay only within their season window (mobile and stationary treated symmetrically); utilization is capped at 365 days/yr. Company claims (specs, 20+ applications, 4–8× thesis) cite specific pages of poweredison.com in-app.

## Run it

Open `index.html` in any browser, or use the live deployment. Works offline; zero dependencies.

Sources: [poweredison.com](https://poweredison.com/) · [technology](https://poweredison.com/technology) · [solutions](https://poweredison.com/solutions) · [about](https://poweredison.com/about) · [investors](https://poweredison.com/investors)

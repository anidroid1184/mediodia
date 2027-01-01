# Mediodía

**[Open Mediodía](https://anidroid1184.github.io/mediodia/)** (in Spanish)

It was born as the second version of [MiTechoRentable](https://github.com/anidroid1184/Hackaton), the platform that team RootWave built at the TINKU Hackathon 2026. It simulates the operation of 212 solar plants in Colombia: what each one generates, what breaks, how much money is lost and which contracts will not be met.

![The fleet at 11:30 in the morning](docs/flota.jpg)

## Why it exists

The original challenge was real: a company with more than 200 plants of different brands cannot check them by hand, and finds out about failures late. The first version showed what the dashboards would look like, with fixed data on each screen.

This version puts physics behind the numbers. There is a sun, moving clouds, panels with their electrical curve, and inverters. Faults change the measurements, and a detector has to find them without knowing what happened. It needs no server, database or users: open it and it works.

## Tour

**A plant in 3D.** The sun is where it would be at that time of day. Tap a row of panels to measure it, or cause a fault and watch how it is found.

![Industrial plant with one string disconnected and another one in the shade](docs/planta.jpg)

**Measurements.** The I-V curve of the chosen string against the one it would have if healthy. Here you can see the step that shade leaves when the bypass diodes act.

![I-V curve with shade](docs/medidas.jpg)

**Alerts.** Sorted by the money lost every hour, with the evidence and what to do.

![Active alerts](docs/alertas.jpg)

**Contracts.** End-of-month projection, estimated compensation and a report for each plant.

![Contracts at risk](docs/contratos.jpg)

**On a phone.**

<img src="docs/celular.jpg" width="300" alt="The plant on a phone">

## How it is made

React, TypeScript, Vite and three.js. The simulation does not depend on the interface and lives in `src/sim/`:

| File | What it does |
|---|---|
| `sky.ts` | Position of the sun, clouds and irradiance on the plane of the panels |
| `electrical.ts` | I-V curve of a 550 W panel, strings in series and bypass diodes |
| `fleet.ts` | The 212 plants, their brands and what each brand calls its data |
| `plant.ts` | Readings of each inverter at a given minute, with measurement noise |
| `detector.ts` | Diagnosis rules. It only receives readings, never the simulated faults |
| `simulation.ts` | The day minute by minute, alerts, crews and the change of day |
| `contracts.ts` | Compliance, projection and compensation |

Randomness is repeatable: the same day always gives the same weather and the same faults.

### How it detects faults

Every minute it compares what was measured with what the plant should give with that light and that temperature. Since a cloud lowers both, it does not trigger alerts. A rule must hold for 3 or 4 readings in a row before it warns. The tests check that the six faults are recognized in under 5 minutes and that a full day produces no false alerts.

## Install and test

You need Node.js 22 or later.

```bash
git clone https://github.com/anidroid1184/mediodia.git
cd mediodia
npm install
npm run dev      # open the address it shows
npm test         # simulation tests
npm run build    # leaves the site ready in dist/
```

## Make your own version

- **Other plants:** change `CITIES` and `NAMES` in `src/sim/fleet.ts`.
- **Another panel:** change the nameplate data of `MODULE` in `src/sim/electrical.ts`.
- **Other rules:** edit `inspect` and `CONFIRM` in `src/sim/detector.ts`, and run the tests.
- **Other faults of the day:** `faultsOfDay` in `src/sim/faults.ts`.

Every change to `main` is tested and published on its own. In your own copy, first turn on **Settings, Pages, Source: GitHub Actions**.

## What is assumed

The plants, customers, weather, rates and contracts are made up. The electrical model is an approximation for understanding and testing, not for sizing an installation. The CO₂ factor (0.16 kg/kWh) and the minimum availability (97%) are assumptions found in `src/sim/contracts.ts`. It does not connect to real inverters yet.

## Contributing and security

Every change goes through a pull request with automatic checks: commit messages, versions, secrets, vulnerable packages and code analysis. [CONTRIBUTING.md](CONTRIBUTING.md) explains the rules and [SECURITY.md](SECURITY.md) how to report a vulnerability.

## Roadmap

- Read real data with the [backend of the first version](https://github.com/anidroid1184/Hackaton/tree/main/backend), which already translates manufacturer formats.
- Store accounts, history and alerts in a web service.
- Add batteries and the consumption of each customer.
- Keep improving the design.

## Credits

Idea and first version: team RootWave (Juan Sebastian Valencia Londoño, Isabel Allssia Palacio Parra and Santiago Vera Loaiza), TINKU Hackathon 2026. Outline of Colombia: Natural Earth, public domain. MIT license, see [`LICENSE`](LICENSE).

<p align="center"><img src="docs/logo.svg" width="112" alt=""></p>
<h1 align="center">MotorForge</h1>
<p align="center">An engine simulator that, when something breaks, tells you <b>why</b>.</p>
<p align="center">
  <a href="#what-it-does">What it does</a> ·
  <a href="#run-it"><b>Run it</b></a> ·
  <a href="#where-it-is-going">Where it is going</a> ·
  <a href="ARCHITECTURE.md">Architecture (Spanish)</a>
</p>

<p align="center"><img src="docs/cover.webp" alt="A piston with a spark, surrounded by a crankshaft, valves, springs and gears"></p>

<p align="center"><img src="docs/lab.webp" alt="An engine revving in the physics lab until an aluminium connecting rod snaps and the piston comes loose"></p>
<p align="center"><sub>The physics lab: an aluminium connecting rod, one pull too many. Recorded from the program.</sub></p>

Most simulators say *"engine failed"*. MotorForge follows the chain back to where it started.

## Break one yourself

The stock engine makes 189 hp and holds. Now, on the power bench:

1. Fit the **GT3582 turbo**, the **1000 cc injectors** and the **double fuel pump**.
2. Switch to **E85** and ask for **2.4 bar** of boost.
3. Run it. It makes 237 hp and dies at 4000 rpm.

<p align="center"><img src="docs/bench.webp" alt="The bench: parts are changed one by one until the verdict goes from holds to breaks at 4000 rpm"></p>

And this is the part we care about, the answer to *why*:

<p align="center"><img src="docs/failure.webp" width="760" alt="Failure card: real boost 2.1 bar, engine knocking, peak pressure 126.1 bar over a limit of 125.0 bar, piston crown broken"></p>

The turbo never reached the 2.4 bar you asked for. At 2.1 the engine was already knocking, the knock added heat, and the pressure went 1.1 bar over what a cast piston can take. A forged piston or less boost: you decide which.

> **In development.** Today it simulates one built-in reference engine from start to finish. Building your own is on the way. The interface is in Spanish.

## What it does

- **Power bench.** Power and torque curves, knock, fuel, and maps for mixture and ignition timing.
- **Failures you can follow.** Each value in the model remembers what it came from, so a breakage arrives with its causes.
- **Physics lab.** Pistons, rods and crankshaft as real moving bodies. If something breaks, its joints give way and the parts come loose. With engine sound and telemetry.
- **Endurance.** Wear builds up from one run to the next: fatigue, ring lands, heat, bearings.
- **Projects.** Save them, compare two setups on the bench and export to CSV.

## Run it

You need Node.js. It works offline.

```bash
git clone https://github.com/VortexJer/MotorForge.git
cd MotorForge
npm install
npm run dev
```

`npm run dist` builds the Windows installer and `npm test` runs the tests.

## Where it is going

- **3D assembler:** import your own parts (STEP, IGES, STL) and measure bore, stroke and chamber from the geometry.
- **Engine designer:** engines beyond the reference one.
- **Limits from the shape of the part:** formulas and a finite-element solver for imported pieces.

## How faithful it is

It is a simplified model that stays coherent: a single-zone Otto cycle with published correlations (Wiebe, Woschni, Chen-Flynn), not fluid dynamics. The same engine with the same settings always gives the same result.

| Good for | Not for |
|---|---|
| Understanding why a setup breaks | Certifying a real engine |
| Comparing two sets of parts | Predicting your car's exact power |
| Seeing which part gives way first | Exhaust or intake flow design |

[Full design, in Spanish](ARCHITECTURE.md).

**Built with** Electron, React, TypeScript, Three.js and Rapier.

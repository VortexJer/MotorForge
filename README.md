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

Most simulators say *"engine failed"*. MotorForge follows the chain back to where it started:

```
boost 2.4 bar  →  peak pressure 190 bar  →  con-rod load 82 kN  >  buckling limit 74 kN
```

<p align="center"><img src="docs/physics-lab.png" alt="The physics lab: crankshaft, rods and pistons moving inside the open block"></p>

> **In development.** Today it simulates one built-in reference engine from start to finish. Building your own is on the way. The interface is in Spanish.

## What it does

- **Power bench.** Power and torque curves, knock, fuel, and maps for mixture and ignition timing.
- **Failures you can follow.** Each value in the model remembers what it came from, so a breakage arrives with its causes.
- **Physics lab.** Pistons, rods and crankshaft as real moving bodies. If something breaks, its joints give way and the parts come loose. With engine sound and telemetry.
- **Endurance.** Wear builds up from one run to the next: fatigue, ring lands, heat, bearings.
- **Projects.** Save them, compare two setups on the bench and export to CSV.

<p align="center"><img src="docs/dyno.png" alt="The power bench, with the power curve and the verdict on whether the engine holds"></p>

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

It is a simplified model that stays coherent: a single-zone Otto cycle with published correlations (Wiebe, Woschni, Chen-Flynn), not fluid dynamics. The same engine with the same settings always gives the same result. Use it to understand and compare, not to certify a real engine.

[Full design, in Spanish](ARCHITECTURE.md).

**Built with** Electron, React, TypeScript, Three.js and Rapier.

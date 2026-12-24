# Combustion Lab 3D

An interactive 3D engine simulator. Start an engine, hold the gas, then slow time down and look inside to see how all four strokes work together.

It is one HTML file with no libraries, no build step and no network requests. The engines and their sound are generated in code.

## Run it

Download `combustion-lab-3d.html` and open it in a modern desktop browser with WebGL2. It works offline.

**Try this first:** choose **I4**, open the **Side bank** view, press **Freeze**, then drag the **Crank angle** slider.

## Engines

| Layout | Presets |
| --- | --- |
| Inline | I3, I4, I5, I6 |
| Boxer | Flat-4, Flat-6 |
| V | V6, V8 cross-plane, V8 flat-plane, V10, V12 |
| W | W12, W16 |
| Radial | 5 and 7 cylinders |
| Custom | 1 to 100 cylinders, 0° to 180° bank angle, three firing patterns |

## Features

- **Moving parts:** pistons, rods, crankshaft, camshafts, valves, springs and flywheel, all tied to the crank angle
- **Colour-coded strokes:** intake is blue, compression is amber, power is orange and exhaust is grey
- **Look inside:** solid, cutaway, glass or hidden block
- **Control time:** slow motion from 0.05× to 1×, freeze, and 10° steps
- **Engine behaviour:** starter, idle, throttle, load, rev limiter and stalling
- **Live readouts:** RPM, estimated power and torque, firing order, and a 720° cycle chart
- **Generated sound:** follows each engine's firing intervals and RPM, with optional turbo whistle and exhaust pops

## Controls

Drag to orbit, scroll to zoom, and right-drag or `Shift` + drag to pan.

| Key | Action |
| --- | --- |
| `I` | Start or stop the engine |
| `W`, `Space` or `↑` (hold) | Gas |
| `F` | Freeze |
| `[` and `]` | Step the crank back or forward 10° |
| `M` | Mute |
| `1` to `6` | Overview, Front timing, Side bank, Crank underside, Top valves, Exhaust headers |

## How it works

- **Motion:** a slider-crank solver works out each piston and rod position from the crank angle. Radial engines use a master rod with linked rods.
- **Rendering:** hand-written WebGL2 with instancing, so repeated parts are drawn together. Models get simpler above 16 cylinders and again above 48.
- **Sound:** each cylinder adds a pressure pulse at its own firing angle. This is why the cross-plane V8 sounds rougher than the flat-plane one.

## Good to know

- Power and torque are estimates, not measurements of real engines.
- Some firing orders, including the W12 and W16, may not match a specific production engine.
- W and radial engines fire up to about 6° away from the piston's exact top position, because their geometry is simplified.
- On slower graphics hardware, the 3D view lowers its sharpness to stay smooth.
- Tested in Firefox on Windows. Chrome, Edge and Safari have not been tested yet.

# DC Circuit Simulator

A browser-based DC circuit simulator built with plain HTML, CSS and JavaScript using an AI coding assistant.

**Live demo:** https://fahad2212-arch.github.io/Dc_circuit_simulation/

## Features
- Place DC sources, resistors, wires and ground on a grid
- Edit every resistor and source value (with units) in a values panel; results update live
- Solves the circuit with modified nodal analysis (G·V = I)
- Shows every node voltage and branch current
- Clear errors for a missing ground, a shorted source and a floating node
- Light and dark mode

## How to use
1. Pick a tool and tap two grid points to place a part (tap once for ground)
2. Change any value in the **Component values** panel, or tap a part with **Edit** to jump to it; use **Delete** to remove a part
3. Press **Run** to solve
4. Tap **12 V test** to load the series test circuit (expected current: 6 mA)

## How the solver works
1. Grid points joined by wires are merged into nodes; ground is node 0
2. The circuit is checked for a missing ground, shorted sources and floating nodes
3. Each resistor adds its conductance (1/R) to the G matrix; each voltage source adds one extra row
4. The system is solved with Gaussian elimination
5. Branch currents are found from I = (V₁ − V₂) / R

## Files
- `index.html` – the simulator
- `PROMPTS.md` – every prompt used and whether it worked

## Roadmap
- [x] Setup and series circuit
- [ ] Solver checked against 10 hand calculations
- [ ] Full editor (rotate, undo, save and load, switch)
- [ ] Current animation and live labels
- [ ] Two extras

Semester project for Habib Wajid's course.

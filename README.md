# Gravity simulation

An interactive n-body gravity simulation in the browser, in 2D or 3D. Live at https://prosodic.net/gravity-sim/ under the title *Philosophiæ Naturalis Principia Mathematica*.

## How it works

- **Gravity.** Every pair of particles attracts by Newton's law, F = G·m₁·m₂/r², with G set by the gravity slider. Distances under 15 px count as 15 px, which caps the force on close passes.
- **Motion.** Each frame updates every particle's velocity from its net force, then its position from the new velocity (semi-implicit Euler).
- **Collisions.** Particles that come close enough merge. The merged particle keeps the pair's total mass and momentum, sits at their center of mass, and has the combined area of both.
- **Walls.** Particles bounce off the edges, losing 30% of their speed by default.
- **Mass ellipsoid.** The app takes the covariance of the particles' positions, weighted by mass, finds its principal axes with a Jacobi eigen decomposition, and draws the resulting ellipse or ellipsoid. The ellipsoid settings choose how much of the mass it covers.
- **3D mode.** Particles get depth, and the ones farther from the camera are drawn smaller and fainter.

## Controls

Pause, reset, switch between 2D and 3D, hide the dots, change gravity and turn trails on or off. More force and ellipsoid settings are under Advanced physics. Add particles in batches (count and mass), with a preset, or by clicking on the canvas.

## Running it

```sh
npm install
npm run dev        # dev server at http://localhost:8080
npm run typecheck
npm run lint
```

GitHub Pages serves the built files in `docs/`. After changing the source, run `npm run build` and commit the updated `docs/` folder.

## Code

Built with React, TypeScript, Vite and Tailwind.

| File | Contents |
|---|---|
| `src/utils/physics.ts` | Gravity, integration, wall bounces, merging |
| `src/utils/massAnalysis.ts` | Covariance, eigen decomposition, the ellipsoid |
| `src/utils/renderer.ts` | Canvas drawing, depth in 3D, trails |
| `src/hooks/useSimulation.ts` | The simulation loop and its state |
| `src/components/` | The canvas and the control panels |

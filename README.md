# Three.JS-Animated-Scenes

Reusable **Three.js animated scenes** designed for **hero sections** in modern web applications.

This repository is a **scene library**, not an application.

---

## Philosophy

- no global CSS
- no runtime side-effects
- no framework lock-in
- strict TypeScript
- copy–paste friendly

Each scene is:

- self-contained
- React-based
- Three.js-driven
- safe to embed in production UIs

---

## Installation

```bash
npm install three-hero-animations
```

### Peer dependencies (required in host app)

- react >= 18
- react-dom >= 18
- three >= 0.180

---

## Usage

```tsx
import { IsometricCubes } from 'three-hero-animations';

export default function Hero() {
  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <IsometricCubes />
    </div>
  );
}
```

The component fills its parent container.  
Control layout at the integration level.

---

## Available Scenes

### IsometricCubes

Animated isometric grid of cubes with:

- dynamic edge rendering
- camera depth control
- vignette-friendly composition
- performance-safe instancing

Location:

```text
src/lib/scenes/IsometricCubes
```

---

## Project Structure

```text
src/
├─ lib/        # library source (exported)
│  ├─ index.ts
│  └─ scenes/
│     └─ IsometricCubes/
├─ demo/       # local sandbox (not published)
dist/          # build output
```

Only `dist/` is published.

---

## Build

```bash
npm run build
```

Outputs:

- dist/index.js
- dist/index.d.ts

---

## Design Constraints

- no DOM access outside `useEffect`
- no global state
- no CSS injection
- no side effects on import

Scenes are inert until mounted.

---

## License

MIT

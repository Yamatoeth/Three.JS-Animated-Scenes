# IsometricCubes

Isometric cube grid animation designed for **hero sections** and large background surfaces.

This scene is **visual-first**, GPU-conscious, and framework-agnostic.

---

## Purpose

- background animation
- no user controls
- no UI interaction
- no scene switching

Designed to sit behind content without competing for attention.

---

## Usage

```tsx
import { IsometricCubes } from 'three-hero-animations';

export function HeroBackground() {
  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <IsometricCubes />
    </div>
  );
}
```

The component automatically fills its parent container.

---

## Configuration

All tweakable values live in `config.ts`.

You can adjust:

- grid density
- cube size and spacing
- camera distance and angle
- edge colors and opacity
- animation amplitude and speed

No Three.js knowledge is required to modify the configuration.

---

## Technical Notes

- React + Three.js
- no external textures
- no loaders
- no global CSS
- no side effects on import

All DOM access is scoped to `useEffect`.

---

## Performance

- designed for ~25×25 grids by default
- linear GPU cost
- safe for modern desktop and mobile GPUs
- suitable for hero sections and landing pages

---

## Integration Rules

- control layout externally
- do not wrap in strict layout containers
- avoid stacking multiple Three.js scenes

---

## License

MIT

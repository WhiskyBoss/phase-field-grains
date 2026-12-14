# 相場晶粒成長 Phase-Field Grain Growth

Multi-order-parameter Allen–Cahn phase-field simulation of curvature-driven grain growth, in a single self-contained `index.html` (zero external dependencies, zh-Hant UI).

## Features
- Q order parameters ηᵢ on a 64×64 periodic grid; free energy with gradient term κ/2·|∇ηᵢ|², Moelans local potential W·[Σ(−ηᵢ²/2+ηᵢ⁴/4) + γ·Σηᵢ²ηⱼ² + 1/4]
- Explicit Euler integration of ∂ηᵢ/∂t = −L·δF/δηᵢ with stability-limited dt; five-point periodic Laplacian
- Presets: Voronoi polycrystal, shrinking circular grain, stripe grains
- Live statistics: grain count (connected components of dominant order), mean area / equivalent radius, boundary fraction, triple-junction estimate, total free energy
- Sliders for seed count, Q, mobility L, gradient coefficient κ, coupling γ, steps per frame
- `window.__app` exposes the pure core (`stepState`, `grainStats`, `totalEnergy`, `initVoronoi`, …) for headless testing

## Disclaimer
示意／教學模型 (schematic teaching model). Non-profit educational use only. Parameters are in arbitrary units, not calibrated to any real alloy; isotropic boundary energy; no solute drag, particle pinning, texture, or elastic energy. Not for materials design or process decisions.

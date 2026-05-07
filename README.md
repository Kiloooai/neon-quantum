# Neon Quantum

Interactive visualization of the quantum harmonic oscillator — the particle in a parabolic potential well — showing probability densities and energy levels with neon glow.

![Neon Quantum screenshot](https://raw.githubusercontent.com/Kiloooai/neon-quantum/main/screenshot.png)

## What It Does

In quantum mechanics, a particle in a harmonic potential (like a mass on a spring) can only occupy discrete energy states. Each state has a wavefunction ψₙ(x) and a probability density |ψₙ|² showing where the particle is likely to be found.

This toy renders those wavefunctions as neon:

- Adjustable quantum number *n* (0–30) to see excited states
- Adjustable oscillator frequency ω to change the potential curvature
- Probability density shown as a glowing filled curve
- Potential energy curve V(x) = ½ ω²x² drawn for reference
- Horizontal energy line Eₙ = ω(n+½)
- Optional classical particle oscillating at the same energy (shows the contrast between quantum smearing and classical certainty)
- Glow and color mode controls (Cyan, Magenta, Rainbow, Fire)

## Controls

| Slider | Purpose |
|--------|---------|
| Energy level (n) | Quantum state index (0 = ground state) |
| Frequency (ω) | Stiffness of the harmonic potential (0.5–5.0) |
| Glow | Intensity of neon bloom |
| Color mode | Neon palette (Cyan/Magenta/Rainbow/Fire) |

Buttons:

- **Show Classical: ON/OFF** — toggles the moving classical particle
- **Pause Motion** — stops the classical animation

## Interactions

Nothing to drag; just tweak the sliders and watch the wavefunction reshape.

## Technical Notes

We use the analytical solution for the 1‑D quantum harmonic oscillator (ħ = m = 1):

```
ξ = √ω · x
ψₙ(x) = (1/√(2ⁿ n! √π)) · Hₙ(ξ) · e^{-ξ²/2}
|ψₙ|² = probability density
Eₙ = ω (n + ½)
V(x) = ½ ω² x²
```

`Hₙ` is the physicist’s Hermite polynomial, computed via recurrence:
`H₀ = 1`, `H₁ = 2ξ`, `Hₖ = 2ξ·Hₖ₋₁ − 2(k−1)·Hₖ₋₂`.

The plot domain is set to ±2× the classical turning point `A = √(2E/ω²)` so the tails are visible. The vertical scale accommodates both the probability density and the potential curve.

The classical particle moves as `x(t) = A·sin(ω t)` with period `2π/ω`.

## Credits

Part of the Neon build rotation — original, fun, browser‑based toys made with neon aesthetics.

Built and pushed to GitHub: https://github.com/Kiloooai/neon-quantum

# Delphi Crystal Mark — Geometric Specification & 3D Lift Proof

Standalone mark: [`crystal-mark.svg`](crystal-mark.svg) (`viewBox="0 0 32 40"`).

```svg
<svg viewBox="0 0 32 40" fill="none">
  <path d="M16 2L30 29 16 37 2 29 16 2Z" stroke="currentColor" stroke-width="1.2"/>
  <path d="M16 2v35M2 29l14-8 14 8M5 23l11-6 11 6M9 16l7-4 7 4M2 29l14 2 14-2" stroke="currentColor" stroke-width=".8" opacity=".75"/>
</svg>
```

![2D geometric decomposition of the Delphi crystal mark](crystal-mark-decomposition.svg)

## 1. 2D Primitive & Planar Decomposition

The mark has exact bilateral ($C_{1v}$) symmetry across $x = 16$ and decomposes into four stroke layers:

1. **Outer kite silhouette** — `(16,2) → (30,29) → (16,37) → (2,29)`
   - Bounding box: width `28`, height `35` — exact **4 : 5** aspect ratio.
   - Upper isosceles triangle: height `27`, edge `30.41`, top apex angle **54.82°** (within `0.08°` of the tetrahedral half-angle $\arccos(1/\sqrt{3}) = 54.74^\circ$).
   - Lower isosceles triangle: height `8`, edge `16.12`, bottom apex angle **120.51°** (side angles `92.34°`).
2. **Central vertical spine** — `(16,2) → (16,37)` (length `35`).
3. **Three nested ~120° upward chevrons** (parallel ~30° isometric ribs):
   - Top: `(9,16) – (16,12) – (23,16)` — slope $\pm 4/7$ ($\pm 29.74^\circ$, V-angle `120.51°`).
   - Middle: `(5,23) – (16,17) – (27,23)` — slope $\pm 6/11$ ($\pm 28.61^\circ$, V-angle `122.78°`).
   - Base: `(2,29) – (16,21) – (30,29)` — slope $\pm 8/14 = \pm 4/7$ ($\pm 29.74^\circ$, V-angle `120.51°`).
4. **Shallow equatorial crease** — `(2,29) – (16,31) – (30,29)` — slope $\mp 1/7$ ($\mp 8.13^\circ$, V-angle `163.74°`).

As a planar graph, the mark has **$V = 12$** vertices, **$E = 21$** edges, and **$F = 11$** faces ($10$ interior + $1$ exterior; Euler check $V - E + F = 12 - 21 + 11 = 2$). The 10 interior facets form 5 mirror pairs: 2 crown triangles (`F1`), 4 tapered chevron quads (`F2`, `F3`), 2 upper equatorial triangles (`F4`), and 2 basal cap triangles (`F5`).

---

## 2. Exact 3D Polyhedral Lift (Proof & Render)

![4-view 3D proof-of-render of the Delphi crystal mark](crystal-mark-proof-render.svg)

### Theorem

Let $S \subset \mathbb{R}^3$ be the **asymmetric square bipyramid** (square pyramid + shallow lower keel) with **two horizontal square cross-section plates**:

- **Equatorial square ($z = 0$):** half-diagonal $a = 14$ (side $s = 14\sqrt{2} \approx 19.80$), vertices
  $$L = (-14,0,0), \quad R = (14,0,0), \quad P_{\text{back}} = (0,14,0), \quad P_{\text{front}} = (0,-14,0).$$
- **Upper apex:** $A = (0, 0, h)$ with $h = \dfrac{189}{\sqrt{33}} \approx 32.90$ (height-to-base-side ratio $h/s = \dfrac{27}{2\sqrt{66}} \approx 1.662$; true 3D apex angles $33.49^\circ$ face-to-face and $46.10^\circ$ edge-to-edge).
- **Lower keel apex:** $K = (0, 0, -h_k)$ with $h_k = \dfrac{14}{\sqrt{33}} \approx 2.44$.
- **Horizontal cross-section plates** of the upper pyramid at apex-to-base fractions $t_1 = \tfrac{1}{2}$ ($z = 16.45$) and $t_2 = \tfrac{11}{14}$ ($z = 7.05$).

Under orthographic projection at camera elevation $\alpha = \arcsin(4/7) \approx 34.85^\circ$ (within `0.41°` of exact isometric $\arcsin(1/\sqrt{3}) = 35.26^\circ$):

$$\Pi_\alpha(x, y, z) = \bigl(16 + x,\; 29 - z\cos\alpha - y\sin\alpha\bigr), \qquad \sin\alpha = \tfrac{4}{7}, \quad \cos\alpha = \tfrac{\sqrt{33}}{7}.$$

Every one of the 12 SVG vertices equals `round(Π_α)` — exact to `0.00 px` on all 6 principal vertices and $\le 0.50\text{ px}$ (exact half-up integer rounding) on both internal slice rings:

| 3D feature | 3D point $(x, y, z)$ | Exact $\Pi_\alpha$ | SVG coord | Residual |
|---|---|---:|---:|---:|
| Upper apex $A$ | $(0,\; 0,\; 32.90)$ | `(16.00, 2.00)` | `(16, 2)` | **0.00 px** |
| Base left / right $L, R$ | $(\pm 14,\; 0,\; 0)$ | `(2.00, 29.00)` / `(30.00, 29.00)` | `(2, 29)` / `(30, 29)` | **0.00 px** |
| Base back $P_{\text{back}}$ | $(0,\; +14,\; 0)$ | `(16.00, 21.00)` | `(16, 21)` | **0.00 px** |
| Base front $P_{\text{front}}$ | $(0,\; -14,\; 0)$ | `(16.00, 37.00)` | `(16, 37)` | **0.00 px** |
| Lower keel $K$ | $(0,\; 0,\; -2.44)$ | `(16.00, 31.00)` | `(16, 31)` | **0.00 px** |
| Mid slice ($t = 11/14$) left / back | $(-11,0,7.05)$ / $(0,11,7.05)$ | `(5.00, 23.21)` / `(16.00, 16.93)` | `(5, 23)` / `(16, 17)` | 0.21 / 0.07 px |
| Top slice ($t = 1/2$) left / back | $(-7,0,16.45)$ / $(0,7,16.45)$ | `(9.00, 15.50)` / `(16.00, 11.50)` | `(9, 16)` / `(16, 12)` | 0.50 / 0.50 px |

## 3. Notes for CAD / 3D / Brand Use

- **Integer-grid snap residuals:** Because the 2D icon sits on a `32 × 40` integer grid, `(9, 16)` is `+0.50 px` below the true upper kite edge ($y = 15.50$) and `(5, 23)` is `-0.21 px` above it ($y = 23.21$). For CAD, fabrication, or high-resolution 3D rendering, generate directly from the 5-parameter 3D solid $(a, h, h_k, t_1, t_2) = (14,\; 189/\sqrt{33},\; 14/\sqrt{33},\; 1/2,\; 11/14)$.
- **Alternative 3D realization of `(16, 31)`:** Any point $Q = (0, y_q, z_q)$ satisfying $z_q \cos\alpha + y_q \sin\alpha = -2$ projects to `(16, 31)`. The axial keel $K = (0, 0, -2/\cos\alpha)$ yields a closed convex-like asymmetric bipyramid; setting $z_q = 0$ instead gives a recessed in-plane notch $Q = (0, -3.5, 0)$ in the base plane.

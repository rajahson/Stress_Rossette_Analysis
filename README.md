# 2D Stress & Strain Rosette Analysis Web Application

An interactive, self-contained browser application for **2D plane stress transformation (Mohr's circle + rotated stress element)** and **rectangular/delta strain rosette analysis** under isotropic linear elasticity.

> No build tools, server, or external libraries are required. Open `index.html` directly in any browser or host it on **GitHub Pages**.

## Features

1. **2D Stress Analysis (`Tab 1`)**

   * Inputs: normal stresses $\sigma_x$, $\sigma_y$, shear stress $\tau_{xy}$ (supports MPa, kPa, psi), and arbitrary plane angle $\theta$ (`-180°` to `+180°`).

   * Outputs: $\sigma_{avg}$, circle radius $R$, principal stresses $\sigma_1, \sigma_2$, principal directions $\theta_{p1}, \theta_{p2}$, maximum in-plane shear stress $\tau_{max}$, and transformed stresses $\sigma_{x'}, \sigma_{y'}, \tau_{x'y'}$ on the selected plane.

   * **Interactive Mohr's Circle**: Drag directly on the circle (mouse or touch) to rotate the plane angle $\theta$ in real time.

   * **Rotated Stress Element**: Live diagram rotated CCW by $\theta$ with scaled orientation arrows for tension, compression, and shear.

2. **Strain Rosette Analysis (`Tab 2`)**

   * Supports **Rectangular (0°, 45°, 90°)** and **Delta (0°, 60°, 120°)** rosettes.

   * Inputs: measured strains $\varepsilon_a, \varepsilon_b, \varepsilon_c$ in microstrain ($\mu\varepsilon = 10^{-6}$), Young's modulus $E$ (GPa), and Poisson's ratio $\nu$.

   * Outputs: $\varepsilon_x, \varepsilon_y, \gamma_{xy}$ (engineering shear strain), principal strains $\varepsilon_1, \varepsilon_2$, $\gamma_{max}$, principal directions $\theta_{p1}, \theta_{p2}$, shear modulus $G$, Cartesian stresses $\sigma_x, \sigma_y, \tau_{xy}$, and principal stresses $\sigma_1, \sigma_2$.

   * Includes a live **rosette gauge schematic**, **strain Mohr's circle** ($\varepsilon$ vs $\gamma/2$), and a one-click button to send computed stresses to Tab 1.

3. **Validation Suite (`Tab 3`)**

   * Runs the exact live calculation functions against four independently hand-calculated scenarios (two 2D stress cases, one rectangular rosette, one delta rosette).

4. **Equations & Sign Guide (`Tab 4`)**

   * In-app reference for all equations, units, assumptions, and sign conventions.

## Assumptions

* **Plane stress condition:** $\sigma_z = \tau_{xz} = \tau_{yz} = 0$.

* **Material model (rosette conversion):** Homogeneous, isotropic, linearly elastic material ($E > 0$, $-1 < \nu < 0.5$).

* **Small deformations:** Infinitesimal strain theory ($\varepsilon \ll 1$).

* **Consistent units:** Stress tab outputs match selected stress unit (MPa / kPa / psi). In the Rosette tab, $E$ in GPa and $\varepsilon$ in $\mu\varepsilon$ yield stress in MPa via $10^3 \times 10^{-6} = 10^{-3}$.

## Sign Conventions

| Quantity | Positive (+) | Negative (−) | 
| ----- | ----- | ----- | 
| Normal stress ($\sigma$) / strain ($\varepsilon$) | Tension / elongation | Compression / contraction | 
| Shear stress ($\tau_{xy}$) | Acts in $+y$ on the $+x$ face (and $+x$ on the $+y$ face) | Opposite direction | 
| Angle ($\theta$) | Counter-clockwise (CCW) from $+x$ to $+x'$ | Clockwise (CW) | 
| Mohr's Circle vertical axis ($\tau$ or $\gamma/2$) | Plotted **downward** | Plotted **upward** | 

> **Why plot** $\tau$ **positive downward on Mohr's Circle?** With $\tau$ downward, a counter-clockwise (CCW) physical rotation of the stress element by $\theta$ corresponds to a **CCW rotation by** $2\theta$ on Mohr's Circle, eliminating direction confusion.

## Governing Equations

### 1. 2D Plane Stress Transformation

$$
\sigma_{avg} = \frac{\sigma_x + \sigma_y}{2}, \qquad R = \sqrt{\left(\frac{\sigma_x - \sigma_y}{2}\right)^2 + \tau_{xy}^2}
$$

$$
\sigma_1 = \sigma_{avg} + R, \qquad \sigma_2 = \sigma_{avg} - R, \qquad \tau_{max} = R
$$

$$
\theta_{p1} = \frac{1}{2}\,\text{atan2}\!\left(\tau_{xy},\,\frac{\sigma_x - \sigma_y}{2}\right)
$$

$$
\sigma_{x'} = \sigma_{avg} + \frac{\sigma_x - \sigma_y}{2}\cos(2\theta) + \tau_{xy}\sin(2\theta)
$$

$$
\sigma_{y'} = \sigma_{avg} - \frac{\sigma_x - \sigma_y}{2}\cos(2\theta) - \tau_{xy}\sin(2\theta)
$$

$$
\tau_{x'y'} = -\frac{\sigma_x - \sigma_y}{2}\sin(2\theta) + \tau_{xy}\cos(2\theta)
$$

### 2. Strain Rosettes

General strain transformation for a gauge at angle $\theta$:

$$
\varepsilon(\theta) = \varepsilon_x \cos^2\theta + \varepsilon_y \sin^2\theta + \gamma_{xy}\sin\theta\cos\theta
$$

* **Rectangular (0°, 45°, 90°):**
  

  $$
  \varepsilon_x = \varepsilon_a, \qquad \varepsilon_y = \varepsilon_c, \qquad \gamma_{xy} = 2\varepsilon_b - (\varepsilon_a + \varepsilon_c)
  $$

* **Delta (0°, 60°, 120°):**
  

  $$
  \varepsilon_x = \varepsilon_a, \qquad \varepsilon_y = \frac{2\varepsilon_b + 2\varepsilon_c - \varepsilon_a}{3}, \qquad \gamma_{xy} = \frac{2}{\sqrt{3}}(\varepsilon_b - \varepsilon_c)
  $$

### 3. Principal Strains & Plane Stress Hooke's Law

$$
\varepsilon_{avg} = \frac{\varepsilon_x + \varepsilon_y}{2}, \qquad R_\varepsilon = \sqrt{\left(\frac{\varepsilon_x - \varepsilon_y}{2}\right)^2 + \left(\frac{\gamma_{xy}}{2}\right)^2}
$$

$$
\varepsilon_{1,2} = \varepsilon_{avg} \pm R_\varepsilon, \qquad \gamma_{max} = 2R_\varepsilon, \qquad \theta_{p1} = \frac{1}{2}\,\text{atan2}\!\left(\frac{\gamma_{xy}}{2},\,\frac{\varepsilon_x - \varepsilon_y}{2}\right)
$$

$$
\sigma_1 = \frac{E}{1 - \nu^2}(\varepsilon_1 + \nu\varepsilon_2), \qquad \sigma_2 = \frac{E}{1 - \nu^2}(\varepsilon_2 + \nu\varepsilon_1), \qquad G = \frac{E}{2(1+\nu)}
$$

## Validation Results (Hand Calculations vs. App)

### Case 1 — 2D Stress (Combined Biaxial & Shear)

* **Inputs:** $\sigma_x = 80\text{ MPa},\ \sigma_y = -40\text{ MPa},\ \tau_{xy} = 45\text{ MPa},\ \theta = 30^\circ$

* **Hand Check:** $\sigma_{avg} = 20,\ (\sigma_x-\sigma_y)/2 = 60,\ R = \sqrt{60^2+45^2} = 75\text{ MPa}$.

| Quantity | Expected (Hand) | Computed (App) | Status | 
| ----- | ----- | ----- | ----- | 
| $\sigma_1$ (MPa) | 95.00 | 95.0000 | PASS | 
| $\sigma_2$ (MPa) | \-55.00 | \-55.0000 | PASS | 
| $\tau_{max}$ (MPa) | 75.00 | 75.0000 | PASS | 
| $\theta_{p1}$ (°) | 18.43 | 18.4349 | PASS | 
| $\sigma_{x'}$ at $30^\circ$ (MPa) | 88.97 | 88.9711 | PASS | 
| $\tau_{x'y'}$ at $30^\circ$ (MPa) | \-29.46 | \-29.4615 | PASS | 

### Case 2 — 2D Stress (Negative Normal, Shear & Angle)

* **Inputs:** $\sigma_x = -50\text{ MPa},\ \sigma_y = 30\text{ MPa},\ \tau_{xy} = -40\text{ MPa},\ \theta = -20^\circ$

* **Hand Check:** $\sigma_{avg} = -10,\ (\sigma_x-\sigma_y)/2 = -40,\ R = \sqrt{(-40)^2+(-40)^2} = 40\sqrt{2} \approx 56.57\text{ MPa}$.

| Quantity | Expected (Hand) | Computed (App) | Status | 
| ----- | ----- | ----- | ----- | 
| $\sigma_1$ (MPa) | 46.57 | 46.5685 | PASS | 
| $\sigma_2$ (MPa) | \-66.57 | \-66.5685 | PASS | 
| $\tau_{max}$ (MPa) | 56.57 | 56.5685 | PASS | 
| $\theta_{p1}$ (°) | \-67.50 | \-67.5000 | PASS | 
| $\sigma_{x'}$ at $-20^\circ$ (MPa) | \-14.93 | \-14.9303 | PASS | 
| $\tau_{x'y'}$ at $-20^\circ$ (MPa) | \-56.35 | \-56.3533 | PASS | 

### Case 3 — Rectangular Rosette (0°, 45°, 90°), Steel

* **Inputs:** $\varepsilon_a = 400,\ \varepsilon_b = 500,\ \varepsilon_c = -100\ \mu\varepsilon,\ E = 200\text{ GPa},\ \nu = 0.30$

| Quantity | Expected (Hand) | Computed (App) | Status | 
| ----- | ----- | ----- | ----- | 
| $\varepsilon_x$ ($\mu\varepsilon$) | 400.00 | 400.0000 | PASS | 
| $\varepsilon_y$ ($\mu\varepsilon$) | \-100.00 | \-100.0000 | PASS | 
| $\gamma_{xy}$ ($\mu\varepsilon$) | 700.00 | 700.0000 | PASS | 
| $\varepsilon_1$ ($\mu\varepsilon$) | 580.12 | 580.1163 | PASS | 
| $\varepsilon_2$ ($\mu\varepsilon$) | \-280.12 | \-280.1163 | PASS | 
| $\theta_{p1}$ (°) | 27.23 | 27.2312 | PASS | 
| $\sigma_1$ (MPa) | 109.03 | 109.0289 | PASS | 
| $\sigma_2$ (MPa) | \-23.31 | \-23.3146 | PASS | 

### Case 4 — Delta Rosette (0°, 60°, 120°), Aluminum

* **Inputs:** $\varepsilon_a = 300,\ \varepsilon_b = 150,\ \varepsilon_c = -250\ \mu\varepsilon,\ E = 70\text{ GPa},\ \nu = 0.33$

| Quantity | Expected (Hand) | Computed (App) | Status | 
| ----- | ----- | ----- | ----- | 
| $\varepsilon_x$ ($\mu\varepsilon$) | 300.00 | 300.0000 | PASS | 
| $\varepsilon_y$ ($\mu\varepsilon$) | \-166.67 | \-166.6667 | PASS | 
| $\gamma_{xy}$ ($\mu\varepsilon$) | 461.88 | 461.8802 | PASS | 
| $\varepsilon_1$ ($\mu\varepsilon$) | 394.96 | 394.9619 | PASS | 
| $\varepsilon_2$ ($\mu\varepsilon$) | \-261.63 | \-261.6286 | PASS | 
| $\theta_{p1}$ (°) | 22.35 | 22.3523 | PASS | 
| $\sigma_1$ (MPa) | 24.24 | 24.2439 | PASS | 
| $\sigma_2$ (MPa) | \-10.31 | \-10.3135 | PASS | 

## 

## Privacy & Security

This repository contains no personal data, API keys, or external tracking scripts.

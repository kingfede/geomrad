# Geometric Radiation

**Polarization of singularities for the linearized Ricci and scalar curvature equations**

Federico Ferri — preprint, October 2026

📄 **[Read the paper (PDF)](geomrad_nuovo.pdf)**

---

## In one paragraph

Perturb a metric $g$ by a small symmetric 2-tensor $u$. How do the singularities of $u$ behave when its curvature is prescribed? The paper studies the linearized curvature equations

$$
\mathrm{Ric}'(g)\,u = f, \qquad R'(g)\,u = f,
$$

for distributional $u$ and a smooth background metric $g$, Riemannian or Lorentzian. Neither operator is elliptic or of real principal type: both are characteristic at every point of $\dot T^*M$, so the wave front set of $f$ says nothing about that of $u$. The right object is Dencker's *polarization set*, which records over each point of phase space **in which tensorial directions** $u$ can be singular. The answer depends sharply on the signature of $g$.

## Main results

Everything is organized around $|\xi|_g^2 = g^{-1}_x(\xi,\xi)$ and its zero set, the light cone $\Sigma$.

**Riemannian backgrounds: singularities are confined.**
Everywhere in phase space, the singularities of $u$ lie in an explicit subbundle and do not propagate.
- For $\mathrm{Ric}'(g)$ the subbundle is the infinitesimal gauge fibre $\{\xi\otimes\omega+\omega\otimes\xi : \omega\in T^*_xM\}$, i.e. changes of coordinates. The transverse component gains two derivatives over $f$. The gauge component is controlled exactly when $\mathrm{Ric}(g)$ is nondegenerate.
- For $R'(g)$ it is the hyperplane orthogonal to $\xi\otimes\xi-|\xi|_g^2\,g$.
- All these statements are sharp.

**Lorentzian backgrounds: gravitational waves.**
Off the light cone the same confinement holds. On the light cone it fails: the gauge fibre falls inside the Bianchi constraint, and the quotient, of dimension

$$
\frac{n(n-3)}{2},
$$

is the space of **gravitational-wave polarizations**: two in dimension 4, none in dimension 3. On Ricci-flat backgrounds this part of the polarization set propagates along null bicharacteristics. The Schwarzschild metric is worked out as an example.

**Dimension two.**
The Einstein tensor vanishes. The conformal factor obeys an elliptic equation in the Riemannian case and a wave equation in the Lorentzian case. In any signature, $R'(g)$ propagates singularities along the bicharacteristics of a basis of real principal type operators.

## Contents

| Part | Sections |
|---|---|
| 1. Common structure | notation; the linearized equations; degeneracy of the linearized curvature operators; polarization sets |
| 2. Riemannian backgrounds | microlocal gauge projectors; proof of Theorem A; sharpness; the linearized scalar curvature |
| 3. Lorentzian backgrounds | off the light cone, and the failure of confinement on it; proof of Theorem C on the light cone; example: the Schwarzschild metric |
| 4. Dimension two | both signatures side by side; further remarks and open problems |

## Numerical companions

Two repositories illustrate the paper with simulations:
- [geometric_radiation_2d](https://github.com/kingfede/geometric_radiation_2d): dimension two with a Lorentzian background. The conformal factor obeys a wave equation, and singularities travel along null geodesics.
- [gravitational_waves](https://github.com/kingfede/gravitational_waves): dimension four, in Minkowski and Schwarzschild. The two gravitational-wave polarizations travel along null rays, and the Regge–Wheeler ringdown is computed.

## How to cite

```bibtex
@misc{ferri2026geometricradiation,
  author = {Ferri, Federico},
  title  = {Geometric Radiation: Polarization of Singularities for the Linearized Ricci and Scalar Curvature Equations},
  year   = {2026},
  note   = {Preprint}
}
```

## Contact

Comments and questions are welcome: open an issue on this repository.

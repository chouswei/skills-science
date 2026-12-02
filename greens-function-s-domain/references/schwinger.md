# Schwinger's methods for Green's functions (generic)

Applies equally to mechanical, thermal, fluid, chemical, control and circuit systems. Notation: L is the linear operator of the system (after linearization about a stated operating point), J the source (force, heat flow, injected flow, reaction rate, input, current), y the response, G the Green's function with L G = delta.

## 1. Source/response view
- G(t, t') (or G(x, x'; s)) is the response at t (x) to a unit impulse source at t' (x').
- For any source: y(t) = integral G(t, t') J(t') dt' (time-invariant: y = g * J; in Laplace Y(s) = G(s) J(s) plus initial-condition terms). Over space, integrate over the source region as well.
- Linear superposition: the response to J1 + J2 is y1 + y2. This is the whole justification; it fails wherever linearity fails.
- Reciprocity: if L is self-adjoint under the boundary conditions used (e.g. symmetric stiffness, conduction, diffusion with symmetric BCs, passive reciprocal networks), G(x, x') = G(x', x). It does not hold in general for advection, gyroscopic/Coriolis terms, non-reciprocal elements (active gain, gyrators, magnetized media) or non-self-adjoint BCs. Check it; do not assume it.

## 2. Action (variational) principle and generating functional
- Schwinger's quantum action principle derives field equations and Green's functions from variations of an action with external sources. Classical analogue, for a conservative/symmetric system: S[y] = 1/2 <y, L y> - <J, y>. Stationarity (dS/dy = 0) gives L y = J, so y = G J with G = L^-1 (boundary conditions included in the function space).
- Generating functional: W[J] = -S at the stationary point = 1/2 <J, G J>. Then response y = dW/dJ and G = d^2 W / dJ dJ (the second variation). Nonlinear terms in the action give higher derivatives of W, which play the role of Volterra kernels.
- Limit: first-order dissipative systems (friction, resistance, heat conduction in time, chemical relaxation) do not follow from a plain stationary action. Use a Rayleigh dissipation function (mechanics), a doubled-variable formulation, or Schwinger's closed-time-path (Schwinger-Keldysh) method, which gives retarded/advanced response functions for open, damped systems. State which is used.

## 3. Dyson (Schwinger-Dyson) equation for couplings and feedback
- Split the system into a known part with Green's function G0 and couplings Sigma (feedback paths, couplings to neighbouring elements, perturbations). Then
  G = G0 + G0 Sigma G,   equivalently   G = (G0^-1 - Sigma)^-1   (matrix/operator order matters: keep it as written).
- Sign convention: Sigma enters as an added source term, L y = J + Sigma y. A negative feedback gain k appears as Sigma = -k.
- Per-path rule: each coupling path from the function table is its own term, Sigma = Sigma_1 + Sigma_2 + ..., each with its own derived sign and gain. Never fold one path into another or into G0 without a derivation.
- Expanding G = G0 + G0 Sigma G0 + G0 Sigma G0 Sigma G0 + ... (Born series) converges only when the loop gain ||G0 Sigma|| < 1 in a suitable norm; the closed form (G0^-1 - Sigma)^-1 holds whenever the inverse exists.
- If Sigma depends on G itself (self-consistent coupling, e.g. a mean-field or a nonlinear element linearized about the solution), iterate: G_(k+1) = (G0^-1 - Sigma[G_k])^-1 until it stops changing; report the stopping tolerance and whether it converged.
- Any truncation of Sigma (dropping a path, keeping only low order) is an approximation: state what was dropped and why it is small, with a bound if possible.

## 4. Proper-time / parametric representations
- Scalar: for Re(A) > 0, 1/A = integral_0^inf exp(-tau A) dtau.
- Causal pole: with A = s - p and Re(s) > Re(p) (the region of convergence),
  1/(s - p) = integral_0^inf exp(-tau (s - p)) dtau = integral_0^inf e^(p tau) e^(-s tau) dtau,
  i.e. the Laplace transform of g(t) = e^(pt) for t >= 0. The proper time tau is the physical time since the impulse; this is the causal (retarded) choice. The mirror form 1/(p - s) = integral_0^inf exp(-tau (p - s)) dtau needs Re(s) < Re(p) and corresponds to the anti-causal (advanced) solution.
- Matrix/operator: (sI - A)^-1 = integral_0^inf e^(-s tau) e^(A tau) dtau for Re(s) greater than the largest real part of the eigenvalues of A (also for non-normal A). For an operator M with spectrum in Re > 0 (e.g. a damped stiffness or diffusion operator), M^-1 = integral_0^inf e^(-tau M) dtau; e^(-tau M) is the heat-kernel/relaxation kernel.
- Product of denominators: 1/(A B) = integral_0^inf integral_0^inf exp(-tau1 A - tau2 B) dtau1 dtau2 (Re A, Re B > 0), and the Feynman-parameter form 1/(A B) = integral_0^1 dx / [x A + (1 - x) B]^2, valid when x A + (1 - x) B is nonzero on 0 <= x <= 1 (e.g. Re A, Re B > 0). Check: integral_0^1 dx / (B + x(A - B))^2 = [1/B - 1/A] / (A - B) = 1/(A B).
- Uses: read time responses directly from s-domain denominators, bound responses (||e^(A tau)|| bounds give resolvent bounds), and combine cascaded or coupled denominators.

## 5. Worked examples (algebra checked)
### 5a. First-order lag with a feedback coupling
y' + a y = J + Sigma y, with a feedback path Sigma = -k (k > 0 is negative feedback). G0(s) = 1/(s + a).
G = (G0^-1 - Sigma)^-1 = 1/(s + a + k). Pole at -(a + k); g(t) = e^(-(a + k) t) for t >= 0 (from section 4). Born series 1/(s+a) - k/(s+a)^2 + ... converges for |k| < |s + a|. Examples: a thermal mass with conduction loss a plus a proportional controller k; a tank level with outflow a and level feedback k; an RC node with a resistive feedback path.

### 5b. Two coupled lumped elements, each coupling a Sigma term
x1' = -a1 x1 + c12 x2 + J,  x2' = -a2 x2 + c21 x1.
G0 = diag(1/(s + a1), 1/(s + a2)), Sigma = [[0, c12], [c21, 0]] (two separate paths, each with its own sign).
Response of element 1: G11 = 1 / (s + a1 - c12 c21 / (s + a2)).
Check by direct solution: X2 = c21 X1 / (s + a2), so (s + a1) X1 = c12 c21 X1 / (s + a2) + J. The effective self-term c12 c21 / (s + a2) is the round trip through element 2; its sign is the product of the two path signs (positive product: regenerative; negative: degenerative). Poles: (s + a1)(s + a2) = c12 c21. Examples: two thermal masses exchanging heat, two coupled reactors, two masses on a coupling spring (second-order version), two coupled loops in a control plant.

### 5c. 1D diffusion (heat conduction or species diffusion) with fixed ends
u_t = D u_xx on 0 < x < L, u(0) = u(L) = 0, zero initial state, unit point source at x'. Laplace: s U - D U'' = delta(x - x').
With q = sqrt(s/D), x< = min(x, x'), x> = max(x, x'):
G(x, x'; s) = sinh(q x<) sinh(q (L - x>)) / (D q sinh(q L)).
Checks: G = 0 at both ends; G continuous at x'; dG/dx jumps by -1/D at x' (the jump is 1 over the leading coefficient -D). Symmetric in x, x' (reciprocity holds: self-adjoint operator with these BCs). Poles where sinh(q L) = 0 with q nonzero: s_n = -D (n pi / L)^2, n = 1, 2, ...; s = 0 is not a pole. The same form serves a taut string or mass-spring chain in the continuum limit with q from that operator.

## 6. Limits (state which apply)
- Linearity: all of the above needs a linear system or a linearization about a stated operating point and amplitude range.
- Causality: choose retarded (causal) or advanced G explicitly; the region of convergence and the sign in section 4 follow from that choice.
- Boundary and initial conditions determine G; a G without its BCs is incomplete. Nonzero initial state adds separate source terms.
- Convergence: parametric integrals need the stated real-part conditions; the Born series needs loop gain < 1.
- Truncated Sigma is an approximation; state what was dropped.
- Non-self-adjoint or dissipative systems: no reciprocity by default, no plain stationary action; use dissipation functions, doubled variables or closed-time-path methods, and say so.
- Quantum-field conventions (factors of i, time ordering, Feynman vs retarded propagators) do not transfer unchanged to classical engineering G; state the convention.

## 7. Sources (verified 2026-10-29)
- J. Schwinger, "On the Green's functions of quantized fields. I", Proc. Natl. Acad. Sci. USA 37(7), 452-455 (1951). doi:10.1073/pnas.37.7.452
- J. Schwinger, "On the Green's functions of quantized fields. II", Proc. Natl. Acad. Sci. USA 37(7), 455-459 (1951). doi:10.1073/pnas.37.7.455
- J. Schwinger, "The theory of quantized fields. I", Phys. Rev. 82(6), 914-927 (1951) (action principle). doi:10.1103/PhysRev.82.914
- J. Schwinger, "On gauge invariance and vacuum polarization", Phys. Rev. 82(5), 664-679 (1951) (proper-time method). doi:10.1103/PhysRev.82.664
- F. J. Dyson, "The S matrix in quantum electrodynamics", Phys. Rev. 75(11), 1736-1755 (1949). doi:10.1103/PhysRev.75.1736
- J. Schwinger, "Brownian motion of a quantum oscillator", J. Math. Phys. 2(3), 407-432 (1961) (closed-time-path method). doi:10.1063/1.1703727

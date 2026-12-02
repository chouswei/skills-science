---
name: greens-function-s-domain
description: Use when analysing or reviewing a dynamic system (circuit, mechanical, thermal, acoustic, control, line, diffusion or field) through Green's functions in the Laplace s-domain or z-domain, covering impulse response, transfer and state-space matrices, poles and zeros, stability, transients, noise, sampled-data systems, linear time-varying or switched systems, and nonlinear systems handled as a linear core plus a self-consistent source (linearization, Volterra, Dyson, describing function, Lur'e), or checking such a derivation.
metadata:
  version: 1.3.0
---
# Green's function analysis in the s-domain

For an LTI system L[y](t) = f(t), the Green's function is the response to delta(t - t'). Time invariance gives g(t - t'), and the Laplace transform gives Y(s) = G(s) F(s) + initial-condition terms. G(s) is the transfer function. For spatial problems, G(x, x'; s) solves the transformed equation in x with s as a parameter.

## Preconditions (stop if one fails)
1. Linear in the range of interest (no saturation or products of unknowns).
2. Time-invariant coefficients. If not, work with G(t, t') in time.
3. Causal, with the initial state known at t = 0-.
4. State the region of convergence, Re(s) > sigma0.
5. A physical operating point exists: solve the large-signal equations, list every device's region (active, saturated, off, at a rail or limit) and every current direction the model needs, and show they are all consistent. If no consistent operating point exists, stop: there is nothing to linearize, and the result is "no operating point found under the stated data and polarity", not a stability verdict.

## Steps
1. Write the governing equation with units, and name the input, the output and every parameter.
   For circuits, fix one ground and give the sign and range of every rail and port (input, output, each negative or floating supply relative to ground and to its own reference node). Mark each one as data, owner-confirmed or assumed. A verdict that depends on an assumed polarity must say so in its first line, and the assumption goes to the owner as a question before the verdict is released.
   REQUIRED before any sign walk or transfer function (any domain: mechanical, thermal, fluid, chemical, control, circuit):
   - Function table: for each element or port, list what it connects to and every role it plays (input, feedback, reference, source, load, constraint). One connection can play several roles; give each role its own line. Mark any role the sources do not settle as UNVERIFIED.
   - For each output or state variable, list every coupling and trace each one as its own path back into the system, deriving that path's sign and gain separately before summing. Never lump a path into another term (for example, an output that also sets another element's reference is both a reference and a feedback path; each is traced).
   - A blind re-check builds its own function table from the source description of the system; it does not reuse the original analysis's table, paths or framing.
2. Transform it: L{y'} = sY - y(0-), L{y''} = s^2 Y - s y(0-) - y'(0-). Keep the initial conditions as separate forcing terms.
3. Solve for G(s) with a zero initial state and F = 1. For circuits use the impedances R, sL and 1/(sC). For spatial problems, G is continuous at x', dG/dx jumps by 1/(leading coefficient) there, and the boundary conditions hold at both ends.
4. Factor G(s) = K prod(s - z_i) / prod(s - p_j).
   - It is BIBO-stable when G(s) is proper (degree of numerator <= degree of denominator) and every pole has Re(p) < 0. Poles on the imaginary axis are not stable.
   - BIBO stability of G is not internal stability. Check the whole loop, since an unstable mode may be cancelled in G.
   - Each pole is a mode e^(pt); a complex pair gives wn, zeta and a damped oscillation.
   - The relative degree gives the high-frequency roll-off and shows whether g contains a delta at t = 0.
5. Invert by partial fractions (a repeated pole gives t^k e^(pt)) or by residues, g(t) = sum Res[G(s) e^(st)]. A sqrt(s) term means a branch cut (diffusion), and e^(-sT) is a pure delay.
6. The response to the real input is y(t) = integral from 0 to t of g(t - tau) f(tau) dtau, or invert Y = G F.
7. Required checks:
   - Units of G F match the units of Y.
   - Initial value: y(0+) = lim s->inf of sY, valid only if Y is strictly proper. If Y contains a delta at t = 0, take it out first.
   - Final value: y(inf) = lim s->0 of sY, valid only if every pole of sY is in the left half plane.
   - The DC gain G(0) matches the static physics.
   - Loop sign, derived twice and independently: (a) a perturbation walk on the raw system description, covering every path in the function table (raise the output by d, then give the sign of the change at every element, including references measured from a floating or moving datum, such as a floating supply rail, a moving frame, a drifting ambient temperature or a reservoir level); (b) the sign of T(0) from the equations. Both must agree. Do not take the sign from an earlier document or the task wording; if a prompt states the sign, treat it as a hypothesis to test.
   - Check the usual inversion traps: pin labels versus physical pads, NPN versus PNP, follower versus common-emitter, an amplifier whose supply rides on a moving node, and a negative rail where "up" means toward zero.
   - Limits where a parameter goes to 0 or infinity reproduce the known simpler system.
   - Reciprocity G(x, x') = G(x', x) holds for self-adjoint spatial problems. Otherwise G(x, x') = G_adj(x', x)*, where G_adj is the Green's function of the adjoint operator with the adjoint boundary conditions.
   - Distributed systems: expand in eigenfunctions, G(x, x'; s) = sum_n phi_n(x) psi_n(x')* / (s - lambda_n), using biorthogonal pairs phi and psi when the operator is not self-adjoint. When you truncate to N modes, state the convergence and the residual. A pointwise sum converges slowly at x = x', so add a static correction (the quasi-static remainder) or use the closed form.
   - Setting s = jw gives a Bode plot; compare it with a measurement or simulation.

## Matrix form (state space)
Write the system as x' = A x + B u, y = C x + D u.
- The Green's matrix is g(t) = C e^(At) B 1(t) + D delta(t), and G(s) = C (sI - A)^-1 B + D. Entry G_ij is the response at output i to an impulse at input j, which covers MIMO systems.
- The poles of G(s) are the eigenvalues of A only for a minimal realization. Otherwise G's poles are a subset. Zeros come from where the system matrix [[sI - A, -B], [C, D]] loses rank. A mode is hidden when it is uncontrollable (rank [B, AB, ..., A^(n-1) B] < n) or unobservable; check these ranks before trusting a pole-zero cancellation.
- With the initial state: Y(s) = C (sI - A)^-1 x(0-) + G(s) U(s).
- Interconnections: a series connection multiplies the transfer matrices in order (G2 G1, not G1 G2 for MIMO). With u = r - K y (negative feedback, K in the return path) the closed loop r -> y is (I + G K)^-1 G; with u = K (r - y) (K in the forward path, unity feedback) it is (I + G K)^-1 G K. In both, the return ratio is L = G K, and negative feedback means the closed-loop denominator is det(I + L), so L(0) > 0 for a scalar loop. State the sign convention whenever you write a loop. Build a block-diagonal A, then couple the blocks with the B and C blocks.
- Non-normal A (A A^T != A^T A): eigenvalues in the left half plane do not bound transients. ||e^(At)|| can grow by large factors before it decays, as in shear flow, long amplifier chains or advection. Report the peak of ||e^(At)|| over t, or the pseudospectra (the epsilon level sets of ||(sI - A)^-1||), alongside the eigenvalues. The H-infinity norm sup_w ||G(jw)|| bounds the worst-case gain.
- Spatial or networked systems: the discretized operator gives a matrix A. Its resolvent (sI - A)^-1 is the discrete Green's function, and a symmetric A gives reciprocity G = G^T.

- Numerics: compute e^(At) with expm (scaling and squaring) or a Schur form, never with V e^(Lambda t) V^-1 when A is defective or nearly so. Check cond(sI - A) on the frequency grid, and use a balanced realization before computing poles and zeros of a large or badly scaled system.

## Sampled-data and discrete time (z-domain)
- The discrete Green's function is g[k] = C A_d^(k-1) B_d for k >= 1 (plus D at k = 0), and G(z) = C (zI - A_d)^-1 B_d + D.
- A zero-order hold gives A_d = e^(A T) and B_d = integral from 0 to T of e^(A tau) dtau B. Use the matrix-exponential block trick expm([[A, B], [0, 0]] T).
- Stability needs every pole with |z| < 1. The mapping z = e^(sT) aliases frequencies above pi/T, so state the anti-alias filter.
- The hold adds a delay of about T/2 and sampling can add zeros (zeros outside the unit circle for a fast sample of relative degree >= 3). Check them before inverting the plant.

## Random sources (noise)
- For a stationary input with spectrum S_u(w), the output spectrum is S_y(w) = G(jw) S_u(w) G(jw)^H.
- In state space, the steady covariance P solves A P + P A^T + B Q B^T = 0 (Lyapunov equation), and the output covariance is C P C^T.
- State whether a spectrum is one-sided or two-sided, and its units (per Hz or per rad/s).

## Linear parts that make a nonlinear system (matrix view)
Wiring LTI blocks together with sums, gains, integrators and delays always gives another constant (A, B, C, D). Nonlinearity enters only when the matrices depend on the state or the input:
1. **Geometry gives A(x).** Linear springs at angles give x' = A(x) x, where the matrix depends on the configuration (a lateral spring gives a cubic force). Linearize with the Jacobian at x0.
2. **State-dependent switching gives A_sigma with sigma = sigma(x).** Each mode (A_i, B_i) is linear, but the switching rule (a diode, relay, comparator, contact, or backlash) closes over the state. Analyse each mode in the s-domain, match the state at each guard surface, and check stability with a common Lyapunov matrix P (A_i^T P + P A_i < 0 for every i). Each mode being stable is NOT enough. A common P is sufficient but not necessary; if none exists, use multiple Lyapunov functions with a dwell-time bound, or show a destabilizing switching sequence.
   - Sliding mode: if both vector fields point into the switching surface, the state chatters along it. Use Filippov's convex combination (the equivalent control) to get the motion on the surface, and model any real hysteresis or delay that sets the chatter amplitude.
   - Zeno: infinitely many switches in finite time (a bouncing ball with restitution e < 1). The simulation must detect it and stop or regularize, and the claim must say which.
3. **Multiplication gives a bilinear system,** x' = A x + sum_i N_i x u_i + B u (a mixer, a product of states, a modulated gain). Use Volterra kernels from the matrices, for example H2(s1, s2) = C (s1 + s2 - A)^-1 N (s1 - A)^-1 B. Carleman lifting to x (x) x turns it into a larger linear system; state where you truncate.

**Not nonlinear (the trap):** an outside clock driving the switching or the parameters gives a linear time-varying system x' = A(t) x + B(t) u. Superposition holds, and the Green's matrix is the state-transition matrix, g(t, t') = C(t) Phi(t, t') B(t'). For a periodic A(t), use Floquet theory (the monodromy matrix eigenvalues decide stability) or a harmonic transfer matrix in the s-domain. The test is whether sigma or A depends on x or u. If it depends only on t, the system is still linear.

## Source view (nonlinearity as a self-consistent source)
Split the system into its linear part and everything else, and move the everything-else to the right-hand side as a source:
  x' = A x + B u + E phi(x, u)   gives   X(s) = (sI - A)^-1 [x(0-) + B U(s) + E L{phi}](s)
so x = g * (B u + E phi(x)). The Green's function stays linear and exact; all the nonlinearity lives in a source that depends on the solution (a Lur'e loop: linear G with feedback w = phi(z)).
- **Circuits.** By the substitution theorem, replace each nonlinear element by a dependent source carrying its own current or voltage. Linear dependent sources (VCVS, VCCS, CCVS, CCCS) just change the A, B, C, D entries and keep the system linear. A source whose value is a nonlinear function of a branch variable is where the nonlinearity lives, so collect every such source into phi and keep the rest as one linear transfer matrix.
- **Born, Picard or Volterra iteration.** x0 = g * B u, then x_(k+1) = x0 + g * E phi(x_k). Each pass adds one order of the Volterra series. For a scalar smooth phi(x) = a2 x^2 + ..., with a2 = phi''(0)/2 and G_x(s) = (sI - A)^-1 B the input-to-state map, the kernels are H1(s) = C G_x(s), H2(s1, s2) = C (s1 + s2 - A)^-1 E a2 G_x(s1) G_x(s2) (symmetrized in s1, s2), and so on. Use the quadratic-form version for a vector x. Two-tone check: for u = eps (cos w1 t + cos w2 t), the output at w1 + w2 is Re{c e^(j(w1+w2)t)} with c = eps^2 [H2(jw1, jw2) + H2(jw2, jw1)] / 2. Checked numerically on 2026-10-27 against direct simulation to about 1e-10. It converges for all time when the loop gain is small: the Lipschitz constant of phi times the induced gain of g * E (for example its H-infinity norm), below 1 (the small-gain theorem). On a finite interval Picard iteration converges for any Lipschitz phi, but that says nothing about the long-run behaviour.
- **Dyson form.** It acts on the state resolvent R(s) = (sI - A)^-1, not on the input-to-output G. For phi linearized as phi = K x (sign as written, a + source), R_full = R + R E K R_full = (I - R E K)^-1 R = (sI - A - E K)^-1. A frequency-dependent K(s) (a self-energy) moves the poles to the roots of det(I - R(s) E K(s)) = 0, the same as det(sI - A - E K(s)) = 0. The output map is then C R_full B + D.
- **phi must be static.** The iteration, sector and Lipschitz bounds, and Volterra series all assume phi depends only on the present x. They fail for hysteresis (Preisach, Bouc-Wen: a multivalued, rate-independent memory), for several equilibria, and near a bifurcation, where the series radius of convergence is zero. In those cases, add the memory states to x, track each equilibrium separately, or use continuation and numerical bifurcation analysis.
- **Stability of the loop.** Sector bounds on phi feed the circle or Popov criterion on G(s); the describing function is the one-harmonic version of this same loop.
- **Field theory (Schwinger).** A probe source J couples to the field; the vacuum response exp(iW[J]) with W = 1/2 J G J for a free field (the factors of i, the signs and the choice of the Feynman versus the retarded G depend on convention, so state which) identifies the propagator as the Green's function. Interactions appear as higher powers of J, the same structure as the Volterra kernels. Use this view to read propagator results, not as a replacement for the circuit or mechanics steps above.

## Schwinger's methods (details and worked examples: [references/schwinger.md](references/schwinger.md))
Generic across mechanical, thermal, fluid, chemical, control and circuit systems. When to use:
- Source/response view: when several sources act on one linear system, or a response must be predicted for a new source shape; response = G * J, superpose.
- Action / generating-functional view: when the equations come from an energy, Lagrangian or variational principle and you want G as a second derivative; not directly for dissipative first-order systems (see limits there).
- Dyson equation G = G0 + G0 Sigma G = (G0^-1 - Sigma)^-1: when a known simple part is coupled to feedback or neighbouring elements; give each coupling path from the function table its own Sigma term, and state any truncation.
- Proper-time / parametric integrals: to move between 1/(s - p) and the time response e^(pt), to bound resolvents, or to combine products of denominators.

Review rule: state where the linear/source split was drawn, which terms went into phi, and the loop-gain or sector bound that justifies the iteration or stability claim. A split that puts a large term in phi with no bound is a claim with no test.

## When the linearity check fails
Almost every real system is nonlinear; the s-domain Green's function applies only where it is close enough to linear. Pick a route:
1. **Linearize around the operating point.** Find the equilibrium (x0, u0) and check precondition 5 for it, take the Jacobian, and apply the steps above to the small deviations. Find all equilibria, including those at rails, saturation and limits, not just the intended one. State the amplitude range over which it holds and name a test at the edge of that range, such as a step response at two amplitudes that should scale linearly.
   A pole in the right half plane proves only that this equilibrium is unstable. Before any global claim ("never stable", "cannot work"), check the other equilibria and the start-up trajectory with a large-signal method (phase plane, piecewise-linear modes, or simulation of the full nonlinear equations from the real power-on state).
2. **Describing function.** For one static nonlinearity (saturation, relay, dead zone, backlash) in a loop with a linear part, replace it by N(A), its gain for a sine of amplitude A. Solve 1 + N(A) G(jw) = 0 to predict limit cycles. It holds only if G low-pass filters the harmonics.
3. **Phase plane or Lyapunov.** For stability of a low-order system or a large swing, use phase portraits, a Lyapunov function, or the circle or Popov criterion for a sector-bounded nonlinearity.
4. **Volterra series.** For weak, smooth nonlinearity (distortion, intermodulation), use higher-order kernels H2(s1, s2), H3(...), which extend the Green's function. Truncate only with a stated error bound.
5. **Numerical simulation.** For strong or hard nonlinearity (switching, chaos, hysteresis), simulate the full equations, and check the solver step size and tolerance by halving them.
6. **Piecewise linear.** For switching circuits, apply the s-domain within each mode and match states at each switch, or use state-space averaging with its validity stated (switching frequency much higher than the loop bandwidth).

Review rule: a linear result reported for a nonlinear system must state the operating point and amplitude range, plus the test that shows where linearity ends.

## Review stance
- Ask first whether the system has been built or measured. If a working build or bench data exists, it is the reference: a model that says the build cannot work is presumed to have an input error (data that does not match the hardware, pin or polarity mapping, operating point) until each input is re-verified. Record the reconciliation, not just the model result.
- A derived G(s) is a claim. Name the test that could falsify it: a step or impulse test, a frequency sweep, or a measured pole.
- Until that test has run, state the result as conditional on the data, polarity and operating point used. Never write an unconditional verdict about real hardware from a model alone.
- Flag unmodelled poles (parasitics, sensor bandwidth, delay) that fall inside the band of interest.
- Don't invent numbers. Every numeric pole must come from stated component values or a measurement.

## Traps
- Mixing up the 0- and 0+ initial conditions.
- Using the final value theorem on an unstable or oscillating system.
- A pole-zero cancellation that hides an unstable internal mode.
- A Pade approximation of a delay used without stating its error.
- Cascading G1 G2 when stage 2 loads stage 1.

## Output
Give the governing equation, the factored G(s), the poles and zeros with their physical meaning, g(t), the response to the actual input, which checks passed or failed, and the test that could falsify the result.

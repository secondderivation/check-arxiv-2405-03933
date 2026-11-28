# Registered controls · 2405.03933v2

Excerpt from the original prospective protocol. Full source SHA-256 `5cb7910101417d3eda7aa6cbb8df605915abcb35898efb269493e73543c91560`. The observed outcomes and subsequent qualifications are in [Evidence](EVIDENCE.md).

## 2. Controls (run first)

- **K1 CPL system.** The paper's three-equation fit system integrated in N reproduces the closed-form H(z) to 1e-10 relative on [0, 4] for (w0, wa) in {(-1, 0), (-0.827, -0.75), (-0.6, -1.5)}.
- **K2 LCDM limit.** Exponential lambda = 1e-4 and hilltop k^2 = 100 with phi_i = 1e-7: w_Q within 1e-6 of -1, mapped (w0, wa) within 2e-3 of (-1, 0), E < 1e-5.
- **K3 self-fit.** Mapping the closed-form CPL fiducial (-0.827, -0.75), Om = 0.3, returns it with |dw0| < 1e-4, |dwa| < 5e-4, E < 1e-7.
- **K4 grid convergence.** For three mapped examples (exponential lambda = 1.0, hilltop k^2 = 1 phi_i = 0.5, hilltop k^2 = 100 phi_i = 0.05) the mapping on 16001 points changes E by < 2 % relative and (w0, wa) by < 2e-3; integrator rtol 1e-9 versus 1e-11 changes E by < 1e-6 absolute.
- **K5 optimizer.** For every mapped point the best three of the eight starts agree in E within 1e-6 absolute; failures are listed and re-run with 32 starts (planned remedy, not post hoc).
- **K6 trajectory identities.** On each integrated trajectory, |H'/H + 3(1 + w_Q Omega_Q)/2| < 1e-7 (finite difference of the solution against the identity) and rho_Q = 3 H^2 Omega_Q holds to 1e-9.
- **Fidelity gate (G15).** Our machinery speaks for the paper only if at least one printed quantitative result is reproduced: the C3 valley or PCA slope within +-20 % of -4.8, or the exponential family's maximum E in the plotted region <= 0.2 %. If neither, C3-C10 numerical outcomes are `unresolved` pending a transcription review (G5) and the owner is told.

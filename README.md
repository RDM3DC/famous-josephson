# Josephson Relations

*Adaptive-π phase dynamics in superconducting junctions*

**ID:** `famous-josephson`  
**Tier:** famous  
**Units:** OK  
**Theory:** PASS-WITH-ASSUMPTIONS  

## Equation

$$
I=I_c\sin\!\Big(\frac{\pi}{\pi_a}\theta_R\Big),\quad \frac{d}{dt}\Big(\frac{\pi}{\pi_a}\theta_R\Big)=\frac{2e}{\hbar}V
$$

## Description

The DC and AC Josephson relations with adaptive-π scaling. The standard sin(φ) current–phase relation becomes sin(πθ_R/π_a), where π_a is an adaptive period parameter that recovers the classical limit when π_a → π.

## Assumptions

- π_a varies slowly relative to junction dynamics.
- Calibration restores the classical Josephson limit when π_a → π.
- Single-junction, short-junction approximation applies.

## Repository Structure

```
images/       # Visualizations, plots, diagrams
derivations/  # Step-by-step derivations and proofs
simulations/  # Computational models and code
data/         # Numerical data, experimental results
notes/        # Research notes and references
```

## Links

- [TopEquations Leaderboard](https://rdm3dc.github.io/TopEquations/leaderboard.html)
- [TopEquations Main Repo](https://github.com/RDM3DC/TopEquations)
- [Certificates](https://rdm3dc.github.io/TopEquations/certificates.html)

---
*Part of the [TopEquations](https://github.com/RDM3DC/TopEquations) project.*

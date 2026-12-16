# RescueBot — POMDP Navigation in a Foggy 4x4 Grid

A rescue robot must reach a trapped survivor in a foggy grid. It **cannot see where it
is**: it gets only noisy heat readings (Cold / Warm / Hot), and its moves fail 20% of the
time because of debris. So it maintains a **belief** — a probability distribution over
where it might be — and updates that belief with an exact Bayes filter after every move.

MAIB — Reasoning and Decision Making under Uncertainty, Session III, Exercise 2.

## The model

- **Transition** — `T(s'|s,a) = 0.8` for the intended cell, `0.2` for staying put. Walls
  and hazards are treated alike: the robot can never enter a hazard, the move is simply
  wasted.
- **Observation** — `Z(o|s',a)` returns the cell's true heat band with probability `p_a`
  and each wrong band with `(1-p_a)/2`. A **move** reads at `p = 0.7`; a **scan** is a
  slower, careful reading at `p = 0.9`. That accuracy gap is what makes scanning worth
  paying for.
- **Belief** — a histogram over the 16 cells, updated exactly rather than sampled.

Every parameter (survivor cell, hazards, heat bands) sits in one configuration block, so
changing the scenario is a one-line edit. Built on `pomdp_py` for the base classes and
the exact belief update; the transition, observation and reward models are the work here.

## Files

```
RescueBot_POMDP_Sanjay.ipynb   the lab, executed, with the derivations
RescueBot_Belief_Lab.html      belief-tracking dashboard (offline)
RescueBot_Mission_Lab.html     mission dashboard (offline)
```

## Run it

```bash
pip install pomdp-py numpy matplotlib
jupyter notebook RescueBot_POMDP_Sanjay.ipynb
```

The two HTML dashboards are self-contained — open either in a browser.

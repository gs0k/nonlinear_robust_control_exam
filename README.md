# Beam and Ball: Analysis and Feedback Control

In this repository you can find the documentation of my **bachelor's thesis**
in Computer and Electronic Engineering (Università degli Studi di Perugia,
2025): the analysis and feedback control of a Beam and Ball system.

> The thesis is written in Italian.

## Download

- [Thesis (compressed PDF)](doc/thesis.pdf): lightweight version, readable
  directly on GitHub.
- [Thesis (full-quality PDF)](https://github.com/gs0k/bachelor_thesis_beam_and_ball_control/releases/latest):
  original version, available in the Releases section.

## The system

The Beam and Ball is a classic benchmark in control engineering: a ball rolls
along a beam whose tilt angle is controlled by an actuator, and the goal is to
regulate the position of the ball. The system is nonlinear and open-loop
unstable, which makes it a good testbed for feedback control design.

## What the thesis covers

- Modeling of the system and [linearization around the equilibrium point].
- Analysis of the open-loop properties, such as [stability, controllability,
  observability].
- Design of feedback controllers: [e.g. PID, state feedback, LQR].
- Simulation and [experimental validation on the real setup, if present].

## Results

[One or two sentences with the main outcome, e.g. settling time, overshoot,
or robustness to disturbances. Add a plot or a photo of the setup in
`figures/` and show it here with `![Setup](figures/setup.jpg)`.]

## Repository structure

| Path | Description |
|------|-------------|
| [`doc/`](doc/) | Thesis document (compressed PDF) |
| `src/` | [Matlab/Simulink models and scripts, if you add them] |
| `figures/` | [Plots and pictures of the setup] |

## Tools

[Matlab / Simulink / Arduino IDE / ESP-IDF: only those you actually used]

## Author

[Your name], Università degli Studi di Perugia.

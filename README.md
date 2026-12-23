# Boeing 777-200 6-DoF Flight Dynamics & MIMO Control System

This repository contains a **6-Degree-of-Freedom (6-DoF)** nonlinear flight dynamics simulation and a **Multi-Input Multi-Output (MIMO)** control system modeled after the **Boeing 777-200**, accounting for external wind speeds along the x and y axes.


## Key Features
* **6-DoF Aircraft Model:** Full nonlinear rigid-body equations of motion incorporating aerodynamic coefficients, propulsion dynamics, and atmospheric modeling representative of a Boeing 777-200.
* **MIMO Autopilot & Tracking:** Coupled multivariable flight control architecture engineered to simultaneously track reference commands for:
  * **Heading** Ψ
  * **Altitude** h
  * **True Airspeed** TAS
* **Simulation & Analysis:** Scripts and models for trimming, linearization, closed-loop step-response testing, and flight trajectory visualization.

## Repository Structure
* `/model` – Nonlinear 6-DoF equations of motion, aerodynamic lookup tables, and propulsion blocks.
* `/control` – MIMO controller design, trim routines, and state-space linearization scripts.
* `/sim` – Closed-loop simulation environments and reference tracking test cases.

## Getting Started
1. Clone the repository:
   ```bash
   git clone https://github.com

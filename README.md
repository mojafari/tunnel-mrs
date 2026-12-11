# tunnel-mrs: Coordinated Multi-UAV/UGV Monitoring of Tunnels Under Construction

Simulation code for the RETC 2027 paper *Coordinated Multi-UAV and UGV Systems for Intelligent
Monitoring in Tunneling and Underground Excavation* by M. Jafari, B. Azarfar, B. Abbasi, and S. Rezaei.

## Code availability

The complete simulation code will be made publicly available in this repository upon acceptance of the paper.

## Overview

The package simulates a fleet of task-specialized unmanned aerial vehicles (UAVs) and unmanned ground
vehicles (UGVs) that monitor a tunnel under construction. The fleet performs lining inspection,
convergence monitoring, crack detection, gas sensing, and embedded-sensor data collection. The
framework combines:

- a priority-weighted auction that reallocates tasks when anomalies are reported or robots fail
- cross-modal confirmation of every candidate anomaly
- adaptive bisection to locate gas inflows
- energy-safe UAV battery exchange on mobile UGV landing pads
- communication-aware data return

The scripts reproduce every figure and table in the paper from 1,345 simulated missions.

## Citation

If you use this code, please cite:

> Jafari, M., Azarfar, B., Abbasi, B., and Rezaei, S. 2027. Coordinated multi-UAV and UGV systems for
> intelligent monitoring in tunneling and underground excavation. In *Proceedings of the Rapid
> Excavation and Tunneling Conference (RETC 2027)*. Englewood, CO: Society for Mining, Metallurgy &
> Exploration.

## Contact

Mohammad Jafari, Robotics Engineering Program, Columbus State University

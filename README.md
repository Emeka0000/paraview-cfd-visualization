CFD Temperature and Flow Visualization — ParaView
Overview
Scientific visualization of a disk outlet CFD simulation using ParaView 6.1.1. The dataset (disk_out_ref.ex2) contains multi-species gas flow data including temperature, velocity, and chemical species concentrations (CH4, H2, AsH3, GaMe3).
Pipeline
Loaded disk_out_ref.ex2 and colored by temperature field
Applied Clip filter to expose the internal geometry
Applied Stream Tracer using Runge-Kutta 4-5 integration to visualize flow paths through the domain
Screenshots
<img width="937" height="685" alt="image" src="https://github.com/user-attachments/assets/2854171e-6683-4492-ae55-bee94db35892" />
<img width="1161" height="648" alt="image" src="https://github.com/user-attachments/assets/28c43c02-b871-41b7-8c4e-8f9f56d18b8e" />

Tools Used
ParaView 6.1.1
Dataset: disk_out_ref.ex2 (ParaView sample data)

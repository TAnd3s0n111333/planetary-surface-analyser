# Planetary Surface Analyser

**AI-Driven Analysis of Planetary Terrain and Resources**

## Overview

The Planetary Surface Analyser is an AI-assisted pipeline for analysing planetary surface data to infer terrain structure, material composition, and potential resource availability.

It serves as a **feeder system** into the STC environment modelling pipeline.

## Scope

This repository includes:
- Data ingestion and preprocessing
- Terrain and feature analysis
- Resource inference models
- Environmental parameter estimation

Primary data sources may include orbital imagery and simulated datasets.

## What This Repository Is Not

- A mission-ready scientific instrument  
- A definitive geophysical model  
- A closed-loop planning system  

Outputs are probabilistic and uncertainty-aware.

## Repository Structure

planetary-surface-analyser/
├── src/
│ ├── data/ # Data loading and preprocessing
│ ├── models/ # ML and analytical models
│ ├── inference/ # Prediction and estimation pipelines
│ └── utils/
├── notebooks/ # Exploratory analysis
└── README.md

markdown
Copy code

## Relationship to the STC

Outputs from this system are used to:
- populate STC environment models
- inform module placement constraints
- seed simulation scenarios

## Status

**In Development**  
Initial focus on terrain classification and feature detection.

## License

Apache License 2.0

## Author

Toby Anderson  
Robotics & Mechatronics Engineering (AI) — Monash University

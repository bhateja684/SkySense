# SkySense

## An Aerial Sensing Platform for Environmental Intelligence

### Overview

SkySense is an ongoing aerial sensing and environmental intelligence platform centered around a custom-built quadcopter designed for future remote sensing, computer vision and machine learning applications.

The project combines embedded systems, flight control, sensing infrastructure and environmental data acquisition into a unified research platform. While the current focus is on flight stability, system integration and aerial data collection, the long-term vision is to leverage aerial observations for machine learning-driven understanding of complex real-world environments.



## Research Motivation

Many environmental and geospatial challenges require observations that are difficult to obtain from ground-based systems alone. Drones provide a unique perspective for capturing spatial information, monitoring ecosystem dynamics and collecting data for intelligent decision-making systems.

SkySense was initiated as a step toward developing a scalable aerial sensing framework capable of supporting future research in:

* Remote Sensing
* Environmental Monitoring
* Computer Vision
* Scientific Machine Learning
* Uncertainty-Aware Classification
* Geospatial Intelligence

The project serves as a bridge between hardware systems and data-driven environmental understanding.



## Hardware Configuration

The current SkySense platform consists of:

| Component                   | Description                                |
| --------------------------- | ------------------------------------------ |
| Arduino Uno                 | Primary flight controller                  |
| F450 Drone Frame            | Quadcopter structural platform             |
| MPU6050                     | Gyroscope and accelerometer sensing module |
| 4 × Brushless DC Motors     | 1000KV propulsion system                   |
| 4 × ESCs                    | 30A Electronic Speed Controllers           |
| 4 × Propellers              | 8-inch propulsion system (2 CW + 2 CCW)    |
| Li-Po Battery               | 2200mAh power source                       |
| FS-CT6B Transmitter         | Remote control system                      |
| Receiver Module             | Communication interface                    |
| WiFi Camera Module          | Aerial image and video acquisition         |
| LM2596 Voltage Regulator    | Camera power regulation                    |
| Jumper Wires and Connectors | System integration and electrical routing  |


## Current Development

Current work includes:

* Quadcopter assembly and integration
* Flight controller implementation using Arduino
* Sensor calibration and stabilization
* Flight testing and performance validation
* Power management and hardware optimization
* Camera module integration for aerial observations

The platform is currently capable of stable flight and serves as the foundation for future sensing and perception research.


## Ongoing Research Direction

A major research direction of SkySense is the acquisition and analysis of aerial imagery for machine learning applications operating under real-world uncertainty.

Current and future investigations include:

* Aerial image and video collection
* Environmental and land-cover monitoring
* Dataset generation for remote sensing applications
* Machine learning-based classification of real-world environments
* Understanding model behaviour under uncertainty, distribution shifts and changing environmental conditions
* Integration with TerraTwin for ecosystem modelling and environmental forecasting

The long-term objective is to transform SkySense into a research platform capable of supporting intelligent environmental monitoring and data-driven ecosystem understanding.


## Acknowledgements

The initial drone architecture, flight-control concepts and code were developed with reference to the educational work of Joop Brokking YMFC-AL project, whose open educational resources provided valuable guidance on quadcopter design and control principles.

SkySense extends these foundations through independent hardware integration, implementation, testing, aerial sensing development and ongoing machine learning research.



## Author

1. Aditya Bhateja 
2. Bhumika Vij


Research Interests:
Scientific Machine Learning • Remote Sensing • Environmental Intelligence • Computer Vision • Uncertainty-Aware Learning • Digital Twins

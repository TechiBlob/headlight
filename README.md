# Headlight

Headlight is an open-source, hardware-independent driving research platform built on openpilot, extending end-to-end learned driving with point-to-point navigation.

Headlight combines a neural driving policy with a global planner, allowing a vehicle to navigate toward a specified destination rather than simply following the road ahead. It is designed to operate on commercially available NVIDIA Jetson hardware and integrate with a variety of vehicle platforms through a modular drive-by-wire architecture.

The project was originally developed as an Electrical and Computer Engineering honors thesis at the Virginia Military Institute (VMI), using a drive-by-wire golf cart as its initial research and development platform.

## Features

Headlight brings together the following capabilities:

* Point-to-point navigation using a dedicated global planner.
* End-to-end lateral and longitudinal driving using the Impala driving model.
* Route planning, maneuver selection, route tracking, and destination management.
* Dual GMSL2 road camera support.
* GPU-accelerated neural network inference using NVIDIA CUDA and tinygrad.
* Camera-based driver monitoring using the Logitech C920.
* GNSS and inertial localization.
* Support for compatible automotive radar systems.
* Modular vehicle interfaces for drive-by-wire control.
* Real-time driving visualization, navigation, and system diagnostics.

Headlight is a supervised driving research platform and is not intended to replace an attentive human driver.

## Architecture

Headlight follows a hierarchical driving architecture that separates global navigation from learned local driving and vehicle-specific control.

```mermaid
flowchart TD
    A[Destination] --> B[Global Planner]
    C[Map Data] --> B
    D[GNSS and Localization] --> B
    B --> E[Navigation Intent]
    F[GMSL2 Road Cameras] --> G[Impala Driving Model]
    E --> G
    G --> H[Vehicle Controllers]
    I[Radar] --> H
    J[Driver Monitoring] --> K[Safety and Engagement]
    K --> H
    H --> L[Vehicle Interface]
    L --> M[Steering, Acceleration and Braking]
```

The global planner determines where the vehicle should go, the driving model determines how it should navigate its immediate environment, and the vehicle controllers translate the resulting driving policy into physical vehicle motion.

This separation allows the navigation and driving components to remain largely independent of the vehicle on which they operate.

### Global Planner

The global planner, `globalplannerd`, extends the capabilities of openpilot beyond conventional road-following driver assistance.

Given a destination, the global planner creates a route, tracks the vehicle's position along that route, and generates navigation intent for the driving model.

Its responsibilities include:

* Global route generation.
* Geographic localization and map matching.
* Route progress tracking.
* Maneuver selection and timing.
* Navigation-aware driving model conditioning.
* Detection of route deviations and route recalculation.
* Destination arrival detection.

Rather than directly commanding steering angles, the global planner communicates high-level driving intent to the neural driving policy. The driving model remains responsible for interpreting the road scene and producing appropriate local driving behavior.

### Impala Driving Model

Headlight uses Impala, a pretrained chestnut-class end-to-end driving model developed by comma.ai.

Impala combines a ConvNeXt-XL visual encoder with transformer-based temporal driving policies. It processes narrow and wide camera imagery, historical visual features, maneuver requests, and actuator timing information to predict vehicle motion.

The model provides predictions for:

* Lateral and longitudinal acceleration.
* Future vehicle trajectory.
* Lane boundaries and road edges.
* Lead vehicle position and motion.
* Camera odometry.
* Driving-related behavioral predictions.

Headlight utilizes the model's existing maneuver-conditioning interface to connect global navigation with learned local driving.

The driving model runs natively on NVIDIA GPUs using tinygrad and CUDA, without requiring Qualcomm hardware or an external comma accelerator.

### Driver Monitoring

Headlight retains openpilot's camera-based driver monitoring architecture, adapted to use a Logitech C920 USB camera.

The driver monitoring model runs independently of the primary driving model using tinygrad's CPU LLVM backend. This separation allows the NVIDIA GPU to prioritize driving model inference while maintaining continuous driver monitoring.

## Hardware

Headlight is designed around readily available computing and automotive sensing hardware.

The primary development platform consists of:

| Component | Hardware |
| --- | --- |
| Computing platform | NVIDIA Jetson Orin NX 16 GB |
| Carrier board | Seeed Studio reComputer J4012 |
| Narrow road camera | Sensing ISX031 GMSL2, 60° FOV |
| Wide road camera | Sensing ISX031 GMSL2, 190° FOV |
| Driver monitoring camera | Logitech C920 Pro |
| Radar | Ford Aptiv MRR |
| Vehicle interface | CAN / Drive-by-wire |
| Operating system | Ubuntu Linux |
| Driving inference backend | CUDA |
| Driver monitoring backend | CPU LLVM |

Headlight is not tied exclusively to this hardware configuration. Alternative cameras, sensors, computing platforms, and vehicle interfaces can be integrated through the appropriate software interfaces and calibration procedures.

## Vehicle Support

Headlight's initial development and validation platform is a custom drive-by-wire electric golf cart.

The project retains openpilot's modular vehicle control architecture and leverages opendbc to support further vehicle integrations.

The long-term objective is to enable Headlight to operate across compatible vehicle platforms without requiring changes to its core navigation or driving model architecture.

Vehicle support depends on the availability of suitable steering, acceleration, braking, sensing, and safety interfaces. Compatibility with openpilot alone does not guarantee compatibility with all Headlight capabilities.

## User Interface

Headlight provides a navigation-focused interface for selecting destinations, visualizing the planned route, monitoring driving behavior, and displaying vehicle and system information.

The interface also provides access to engineering diagnostics for development and research, including model predictions, localization, inference performance, sensor status, and vehicle control feedback.

## Development

Headlight is developed primarily for NVIDIA Jetson platforms running Linux. Development and model compilation can also be performed on compatible NVIDIA-equipped Linux workstations, including WSL2 environments.

The project builds upon several open-source technologies:

* [openpilot](https://github.com/commaai/openpilot) — Core driving software and infrastructure.
* [opendbc](https://github.com/commaai/opendbc) — Vehicle interfaces and CAN definitions.
* [tinygrad](https://github.com/tinygrad/tinygrad) — Neural network compilation and inference.
* [msgq](https://github.com/commaai/msgq) — Inter-process communication.
* [rednose](https://github.com/commaai/rednose) — State estimation and filtering.

Headlight replaces comma-specific hardware dependencies with interfaces suitable for generic Linux and NVIDIA Jetson systems, including native camera acquisition, model execution, sensor integration, and hardware management.

## Research Objectives

Headlight investigates whether a pretrained end-to-end driving policy can be extended to perform supervised point-to-point navigation through an independent global planning architecture, without requiring modification of the underlying neural network weights.

The project explores:

* Navigation conditioning of learned driving policies.
* Hierarchical autonomous driving architectures.
* Integration of neural and conventional planning methods.
* Real-time inference on embedded computing platforms.
* Cross-platform vehicle integration.
* Localization and route adherence.
* Driving model performance in low-speed environments.

## Roadmap

- [x] NVIDIA Jetson platform integration
- [x] GMSL2 road camera acquisition
- [x] Native CUDA driving model inference
- [x] Logitech C920 driver monitoring
- [x] Global planning and navigation integration
- [x] Drive-by-wire golf cart integration
- [ ] Native map-conditioned driving models
- [ ] Expanded surrounding-environment perception
- [ ] Additional vehicle integrations
- [ ] Extended simulation and closed-course validation

## Safety

Headlight is experimental research software. It is not a certified autonomous driving system and is not intended for unattended operation or deployment on public roads.

Testing should be conducted in controlled environments with an attentive human supervisor, independent emergency-stop mechanisms, and appropriate vehicle safety systems.

## Acknowledgements

Headlight builds upon the work of comma.ai and the wider openpilot open-source community. Their research, driving models, software infrastructure, and commitment to open-source development make projects such as Headlight possible.

## License

Headlight incorporates software from openpilot and other open-source projects. Their respective licenses and copyright notices remain applicable.

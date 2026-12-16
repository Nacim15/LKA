# ADR-001: Physical Architecture Selection for Lane Keeping Assist (LKA)

**Status:** Accepted  
**System:** Lane Keeping Assist (LKA)  
**Target End-to-End Response Budget:** <= 100 ms (Camera lane detection to EPS steering torque delivery)

## 1. Context & Architectural Drivers
The LKA system must detect lane markings at speeds above 60 km/h, continuously evaluate Time to Line Crossing (TLC), issue visual/haptic driver warnings when TLC < 1.0 s, and apply up to 3.0 Nm of corrective steering torque when TLC < 0.5 s—while allowing immediate driver override and maintaining ASIL-D safety integrity.

## 2. Considered Physical Options
- **Option A — Distributed ECU Topology (Classic CAN 500 kbps):** Standalone LKA ECU communicating with smart camera, body gateway, EPS, and HMI over Classic CAN.
- **Option B — Smart-Camera Integrated LKA:** Vision perception and steering torque control co-hosted inside the windshield camera module, communicating with EPS and HMI via CAN-FD.
- **Option C — ADAS Domain Controller + CAN-FD Bus (Selected):** `FrontCameraModule` streams lane geometry over CAN-FD (2 Mbps) to a central `LKADomainECU` with ASIL-D lockstep partitioning, which arbitrates `WheelSpeedSensorUnit` and `BodyGatewayECU` inputs and commands `EPSActuator` and `InstrumentClusterHMI` over CAN-FD.

## 3. Weighted Trade Study
| Criterion | Weight | Option A | Option B | Option C |
| :--- | :---: | :---: | :---: | :---: |
| End-to-End Latency & Determinism | 30% | 6 (1.80) | 8 (2.40) | **9 (2.70)** |
| Functional Safety Isolation (ASIL-D) | 25% | 7 (1.75) | 5 (1.25) | **9 (2.25)** |
| BOM Cost & Hardware Packaging | 20% | 5 (1.00) | **9 (1.80)** | 7 (1.40) |
| Thermal & Compute Headroom | 15% | 7 (1.05) | 5 (0.75) | **9 (1.35)** |
| Serviceability & OTA Upgradability | 10% | 6 (0.60) | 7 (0.70) | **9 (0.90)** |
| **Total Weighted Score** | **100%** | **6.20** | **6.90** | **8.60** |

**Sensitivity Analysis:** Increasing BOM Cost weight from 20% to 40% yields Option C = 8.05 vs. Option B = 7.45 and Option A = 5.85. Option C remains the clear winner.

## 4. End-to-End Latency Budget (<= 100 ms)
- `FrontCameraModule` (exposure + lane detection): **35.0 ms**
- `CAN-FD Bus` (`laneDataMsg` transmission): **2.0 ms**
- `LKADomainECU` (TLC evaluation + torque computation): **10.0 ms**
- `CAN-FD Bus` (`steeringTorqueCmd` transmission): **1.5 ms**
- `EPSActuator` (assist torque build-up): **15.0 ms**
- **Total:** **63.5 ms** (leaving **36.5 ms** safety margin below the 100 ms system deadline).

## 5. Logical-to-Physical Allocation
- `DetectLaneMarkings` -> `FrontCameraModule`
- `EvaluateLaneDeparture`, `ComputeSteeringTorque`, `ManageDriverWarningAndHMI`, `SuperviseActivationAndOverride` -> `LKADomainECU`
- Vehicle Speed & Turn Signal Acquisition -> `WheelSpeedSensorUnit` & `BodyGatewayECU`
- Steering Torque Execution -> `EPSActuator`
- Driver Visual/Audible Warning & Status -> `InstrumentClusterHMI`
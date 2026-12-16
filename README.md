## Requirements Coverage Summary (`LKA`)

| Level | Target Element | Count | Requirement IDs |
| :--- | :--- | :---: | :--- |
| **Stakeholder (`STK`)** | Driver (Primary) | 5 | `LKA-STK-001` .. `LKA-STK-005` |
| **Stakeholder (`STK`)** | Service Technician | 2 | `LKA-STK-006` .. `LKA-STK-007` |
| **Stakeholder (`STK`)** | OEM Vehicle Engineering | 1 | `LKA-STK-008` |
| **Stakeholder (`STK`)** | Regulatory Authority (UN ECE R79) | 1 | `LKA-STK-009` |
| **System (`SYS`)** | `DetectLaneMarkings` | 5 | `LKA-SYS-001` .. `LKA-SYS-005` |
| **System (`SYS`)** | `EvaluateLaneDeparture` | 5 | `LKA-SYS-006` .. `LKA-SYS-010` |
| **System (`SYS`)** | `ComputeSteeringTorque` | 5 | `LKA-SYS-011` .. `LKA-SYS-015` |
| **System (`SYS`)** | `ManageDriverWarningAndHMI` | 5 | `LKA-SYS-016` .. `LKA-SYS-020` |
| **System (`SYS`)** | `SuperviseActivationAndOverride` | 5 | `LKA-SYS-021` .. `LKA-SYS-025` |
| **System (`SYS`)** | End-to-End Steering Latency Budget | 1 | `LKA-SYS-026` |
| **Component (`SW`/`HW`)** | `FrontCameraModule` | 3 | `LKA-HW-001`, `LKA-SW-001`, `LKA-HW-002` |
| **Component (`SW`/`HW`)** | `WheelSpeedSensorUnit` | 3 | `LKA-HW-003` .. `LKA-HW-005` |
| **Component (`SW`/`HW`)** | `BodyGatewayECU` | 3 | `LKA-SW-002` .. `LKA-SW-004` |
| **Component (`SW`/`HW`)** | `LKADomainECU` | 3 | `LKA-SW-005` .. `LKA-SW-007` |
| **Component (`SW`/`HW`)** | `EPSActuator` | 3 | `LKA-HW-006`, `LKA-SW-008`, `LKA-HW-007` |
| **Component (`SW`/`HW`)** | `InstrumentClusterHMI` | 3 | `LKA-SW-009` .. `LKA-SW-011` |
| **Unit (`UNIT`)** | `LKADomainECU` Python Functions | 3 | `LKA-UNIT-001` .. `LKA-UNIT-003` |
| **Total** | **Full System & Vertical Slice** | **56** | **100% Parent-Linked (0 Orphans)** |
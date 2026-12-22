# MEDISTICK

**A generic IoT retrofit monitoring module for neonatal care equipment. Upgrade, don’t replace.**

[Overview](docs/project-overview.md) · [Hardware](hardware/README.md) · [Software](software/README.md) · [Architecture](docs/system-architecture.md) · [Results](docs/testing-and-results.md) · [Report](reports/original-project-report.pdf)

> [!WARNING]
> **Academic prototype, not a medical device.** It has not been clinically validated or certified. Do not use it with a real infant. UV-C light can injure skin and eyes, and the source materials do not show a verified interlock that keeps UV off while a baby is present.

![Powered MEDISTICK prototype](media/hardware-images/prototype-powered.jpg)

## Introduction
MEDISTICK is a mini project from the Department of Biomedical Engineering, Dr. N.G.P. Institute of Technology, Coimbatore (April 2026). Like a TV streaming stick that makes an ordinary TV smart, it is designed to add IoT monitoring to existing incubators, baby warmers and phototherapy units.

![Retrofit concept](media/project-images/retrofit-concept.png)

## Problem statement
Many neonatal care units in India still work but lack IoT connectivity and remote monitoring. Replacing them is costly, creates electronic waste and is often unrealistic for government and rural hospitals. See [problem statement](docs/problem-statement.md).

## Proposed solution
A low-cost external module reads sensors, sends data to the Blynk Cloud and lets caregivers monitor the unit and switch the UV and blue lights from a phone, without changing the equipment’s core design.

## Objectives
- Design a low-cost, plug-and-play retrofit module.
- Monitor infant and environmental parameters in real time.
- Provide remote monitoring and alerts through a cloud platform.
- Reduce staff workload and electronic waste.

## Key features
- Temperature, pulse and sound readings on a Blynk dashboard
- Baby entry and exit detection with notifications
- Remote UV and blue light switches
- ESP32-CAM video view

## Hardware components
| # | Component | Specification (from sources) | Function |
|---|---|---|---|
| 1 | Arduino UNO | ATmega328P | Main controller |
| 2 | ESP-01 | ESP8266, AT commands | Wi-Fi link to Blynk Cloud |
| 3 | Temperature sensor | DHT11 (report also names LM35) | Temperature inside the unit |
| 4 | Pulse sensor | Photoplethysmography | Heart-rate signal |
| 5 | Sound sensor | Microphone module | Cry detection by sound threshold |
| 6 | Ultrasonic sensor | HC-SR04, about 40 kHz | Baby presence |
| 7 | UV light module | UV-C, 200–280 nm (report) | Sanitisation when unit is empty |
| 8 | Blue LED phototherapy light | About 460–490 nm (report also states 430–490 nm) | Jaundice phototherapy |
| 9 | ESP32-CAM | Camera with Wi-Fi | Visual monitoring |
| 10 | Relay module | Quantity not stated; photo appears to show two | Switches external loads |
| 11 | Power supply | 5 V DC regulated | Powers Arduino and modules |

## Software technologies
| Technology | Use |
|---|---|
| Embedded C / Arduino IDE | Firmware development |
| ESP-01 AT commands | Wi-Fi communication |
| Blynk | Cloud dashboard and mobile app |
| Email alerts | Notifications to parents (described in the report) |

## System architecture
```mermaid
flowchart LR
  S[Sensors] --> A[Arduino UNO]
  A <--> W[ESP-01]
  W <--> B[Blynk Cloud]
  B <--> U[Mobile app]
  A --> R[Relay] --> L[Lights]
  C[ESP32-CAM] --> V[Remote viewing]
```

## Hardware block diagram
Original diagram from the presentation:

![Block diagram](media/diagrams/original-block-diagram.png)

## Working principle
1. The Arduino initialises the sensors and Wi-Fi module.
2. It reads temperature, pulse, sound and distance.
3. Readings are compared with thresholds (values are not documented).
4. The HC-SR04 reports whether the baby is present. The design turns UV off when present and on when absent.
5. Data goes to Blynk, and caregivers can view it and switch lights.

## Implementation
**Hardware:** the prototype is assembled on a clear plastic enclosure used as a demonstration unit. See [hardware](hardware/README.md).

**Software:** the firmware is **not included yet**. The [software guide](software/README.md) shows where to add it.

## Project photographs and dashboard
| Component layout | Blynk dashboard |
|---|---|
| <img src="media/hardware-images/prototype-layout.jpg" width="300"> | <img src="media/project-images/blynk-dashboard.png" width="450"> |

## Circuit diagram
![Circuit diagram](hardware/circuit-diagrams/circuit-diagram.png)

## Applications
Baby incubators, baby warmers and phototherapy units, particularly in rural health centres and small hospitals. [More](docs/applications.md)

## Testing and results
The source materials show an assembled prototype, live Blynk readings and an ESP32-CAM image. They give no accuracy, latency or calibration data. [Details](docs/testing-and-results.md)

## Limitations
- No clinical validation or certification.
- No documented thresholds, calibration or pin map.
- The dashboard pulse gauge (0–700) appears to show a raw sensor value, not beats per minute.
- Humidity and power monitoring appear in concept material only.
- Remote switching means the module is not purely monitoring, unlike the “monitor only” description in some materials.

## Future enhancements
SpO₂ sensing, SpO₂-based oxygen control and a dedicated mobile app. [More](docs/future-enhancements.md)

## Repository structure
```text
MEDISTICK/
├── docs/          project documentation
├── hardware/      components and circuit diagrams
├── software/      software guide and firmware location
├── media/         photos, diagrams, poster
├── reports/       original report and concept notes
└── presentation/  original slide decks
```

## Documentation
[Overview](docs/project-overview.md) · [Problem](docs/problem-statement.md) · [Objectives](docs/objectives.md) · [Architecture](docs/system-architecture.md) · [Working principle](docs/working-principle.md) · [Implementation](docs/implementation.md) · [Testing](docs/testing-and-results.md) · [Applications](docs/applications.md) · [Future](docs/future-enhancements.md) · [Missing items](MISSING_ITEMS.md) · [Contributing](CONTRIBUTING.md)

## Contributors and acknowledgements
**Team:** Muthu Kumar G, Pavithra R, Sowmitha P U  
**Guide:** Dr. R. Sundar · **Head of Department:** Dr. S. Praveen Chakkravarthy

The team thanks the management, principal, project coordinator and staff of Dr. N.G.P. Institute of Technology.

## License
[MIT](LICENSE). Third-party images and institutional marks inside the original documents are not covered.

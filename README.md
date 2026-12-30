<div align="center">
  <h1>ReFormDAQ™</h1>
  <h3>Industrial IoT Edge Data Acquisition System</h3>
  <p>Smart process monitoring for sustainable waste-to-sheet and board manufacturing.</p>
  <p><strong>FERNEX DYNAMICS</strong> · RFDAQ-01 · Hardware Rev 01</p>
  <p>
    <a href="#hardware">Hardware</a> ·
    <a href="#industrial-application">Application</a> ·
    <a href="#system-architecture">Architecture</a> ·
    <a href="#development-roadmap">Roadmap</a>
  </p>
  <img src="images/enclosure.png" alt="ReFormDAQ open and closed enclosure concept" width="100%">
  <p><em>Proposed enclosure and product appearance.</em></p>
</div>

---

## Overview

**ReFormDAQ™** is a custom ESP32-S3-based industrial IoT data acquisition platform designed by FERNEX Dynamics for waste-to-sheet and recycled board manufacturing.

It brings process temperature, hydraulic pressure and material-weight measurements into a single edge device. The system is designed to provide local logging and network telemetry, helping operators understand process variation, investigate defects and build a traceable manufacturing history.

Rather than relying on an ordinary development board, ReFormDAQ introduces a dedicated PCB with industrial sensor interfaces, integrated switching power supplies, Ethernet, RS485 and a proposed protective enclosure.

> **Project status:** PCB layout and product concept completed; prototype fabrication, hardware bring-up, calibration, firmware integration and industrial validation remain pending. The system is intended for monitoring, not safety-critical machine control.

## Key features

- Four independent thermocouple measurement channels.
- Two 4–20 mA industrial pressure measurement channels.
- One strain-gauge load-cell measurement interface.
- ESP32-S3 edge processing with Wi-Fi and wired Ethernet.
- RS485 interface for optional Modbus integration.
- USB-C programming and servicing.
- MicroSD interface for local data logging.
- Integrated 24 V → 5 V → 3.3 V power conversion.
- Dedicated field-input, USB and power-protection circuits under engineering validation.
- Three distinct hardware status indicators.
- Proposed network dashboard, historical trends, alarms and batch traceability.

## Hardware

<div align="center">
  <img src="images/pcb.webp" alt="ReFormDAQ Rev 01 PCB design" width="85%">
  <p><em>PCB design render — not a photograph of a manufactured PCB.</em></p>
</div>

### Technical specifications

| Feature | Design specification |
| :--- | :--- |
| Product | ReFormDAQ™ |
| Model | RFDAQ-01 |
| PCB revision | 01 |
| Microcontroller | ESP32-S3-WROOM-1 |
| Power input | Nominal 24 V DC, regulated external supply |
| Onboard buck regulators | LMR36520 (5 V), AP63203 (3.3 V) |
| Temperature inputs | 4 × MAX31856 thermocouple interfaces |
| Analogue inputs | 2 × 4–20 mA pressure inputs, ADS1115-based ADC |
| Weighing interface | HX711-based strain-gauge acquisition |
| Field communication | THVD1410 RS485; proposed Modbus RTU |
| Ethernet | W5500-based interface |
| Wireless networking | ESP32-S3 Wi-Fi |
| Storage | MicroSD |
| Service interface | USB-C |
| Indicators | NET (blue), PWR (green), STAT (yellow) |

The table summarizes the design intent. Final part variants, pin mappings, sensor ranges, electrical ratings and footprint assignments must be checked against the released KiCad files and BOM.

### Status LEDs

| Indicator | Colour | Intended meaning |
| :--- | :--- | :--- |
| NET | Blue | Network connection or activity |
| PWR | Green | Power available |
| STAT | Yellow | Firmware or acquisition status |

The firmware must define actual indicator behaviour and any blink patterns.

### External interfaces

<div align="center">
  <img src="images/connections.png" alt="Conceptual industrial connection overview" width="100%">
</div>

| Interface | Proposed equipment | Manufacturing purpose |
| :--- | :--- | :--- |
| TC1 | Thermocouple | Upper platen temperature |
| TC2 | Thermocouple | Lower platen temperature |
| TC3 | Thermocouple | Material heating temperature |
| TC4 | Thermocouple | Cooling-zone temperature |
| PRESS 1 | 4–20 mA pressure transmitter | Hydraulic pressure monitoring |
| PRESS 2 | 4–20 mA pressure transmitter | Secondary process pressure |
| LOAD CELL | Full-bridge strain-gauge load cell | Raw material or batch weight |
| 24 V DC | Regulated industrial DC supply | Device power |
| Ethernet / Wi-Fi | Factory network | Telemetry and remote monitoring |
| RS485 | PLC or HMI | Optional fieldbus integration |
| MicroSD | Compatible memory card | Local data records |
| USB-C | Engineering workstation | Development and servicing |

The image is a functional connection illustration, **not a pin-by-pin electrical wiring diagram**. Confirm transmitter loop supply, connector polarity, grounding, isolation and sensor compatibility before connection.

## Industrial application

<div align="center">
  <img src="images/industrial-deployment.png" alt="Conceptual ReFormDAQ installation beside a waste-to-sheet hydraulic press" width="100%">
  <p><em>Illustrative industrial deployment and demo dashboard.</em></p>
</div>

ReFormDAQ is designed to support a production line that converts recovered material into rigid sheets and boards.

| Manufacturing stage | Data collected |
| :--- | :--- |
| Material feeding | Incoming material weight |
| Heating | Platen and processing-zone temperatures |
| Hydraulic pressing | Pressure and temperature profiles |
| Cooling | Cooling-zone temperature |
| Batch completion | Timestamped readings and process history |

### Expected business value

- Improved visibility into manufacturing conditions.
- Repeatable process profiles for comparing production batches.
- Evidence for investigating quality deviations.
- Historical process records and traceability.
- A foundation for quality analytics and predictive maintenance.

These are intended benefits; performance improvements have not yet been measured or independently validated.

## System architecture

```mermaid
flowchart LR
    TC["4 × Thermocouple"] --> DAQ["ReFormDAQ\nESP32-S3"]
    P["2 × 4–20 mA Pressure"] --> DAQ
    W["Load Cell"] --> DAQ
    DAQ --> SD["MicroSD logging"]
    DAQ <-->|"RS485 (optional)"| PLC["Existing PLC / HMI"]
    DAQ -->|"Ethernet / Wi-Fi"| MQTT["MQTT broker"]
    MQTT --> API["Node-RED / backend"]
    API --> DB[("Time-series database")]
    DB --> UI["Grafana dashboard"]
    SAFE["Machine safety systems\nIndependent PLC / interlocks"] -.- PLC
```

**Suggested software stack:** ESP-IDF or PlatformIO for firmware, MQTT for telemetry, Node-RED for integration, InfluxDB or TimescaleDB for time-series storage, and Grafana for the dashboard. These are proposed choices, not a claim of a completed software implementation.

### Dashboard requirements

- Live readings for four temperatures, two pressures and material weight.
- Timestamped trend charts and per-batch historical data.
- Device connectivity, sensor validity and data freshness.
- Configurable monitoring thresholds and deviation alerts.
- Clear offline indication and recovery of buffered telemetry.
- Demo values clearly separated from measured process data.

### Example telemetry

Proposed topic: `reformdaq/RFDAQ-01/telemetry`

```json
{
  "schema_version": 1,
  "device_id": "RFDAQ-01",
  "batch_id": "DEMO-001",
  "timestamp": "2026-12-30T00:00:00Z",
  "demo": true,
  "temperature_c": {
    "tc1": 170.0,
    "tc2": 168.0,
    "tc3": 162.0,
    "tc4": 48.0
  },
  "pressure_bar": {
    "press1": 80.0,
    "press2": 78.0
  },
  "weight_kg": 12.5
}
```

All values above are synthetic examples for testing the software schema, not process setpoints or measured manufacturing data. Invalid measurements should be reported as invalid or null, not silently substituted with zero.

## Security and reliability

The proposed design follows a defence-in-depth approach:

- Unique device credentials and authenticated MQTT connections.
- TLS-protected telemetry with broker certificate validation.
- Segmented industrial network and least-privilege broker ACLs.
- Read-only monitoring by default; no remote machine actuation.
- Secure handling of configuration and secrets; never commit credentials.
- Firmware watchdog, sensor error handling and local buffering.
- Signed firmware and controlled OTA updates where implemented.
- Secure CI/CD with dependency scanning, secret scanning and firmware build checks.

These controls are planned and must be implemented and tested. Machine safety interlocks, emergency stops and press control remain independent of ReFormDAQ.

## Proposed enclosure

The enclosure concept uses a transparent cover, dark polymer base, printed branding, mounting standoffs, cable glands and DIN-rail or panel mounting.

The one-sided printed navy label remains visible from the front of the closed lid; its plain backing is visible when opened. Exact mechanical dimensions, connector cutouts, thermal clearances, material suitability and cable strain relief must be verified against the final PCB and installation environment. No IP or compliance rating is claimed.

## Repository layout

The current presentation package contains this README and its four image assets. The following structure is recommended as the engineering files become available:

```text
ReFormDAQ/
├── README.md
├── images/
│   ├── pcb.webp
│   ├── enclosure.png
│   ├── connections.png
│   └── industrial-deployment.png
├── hardware/                 # Planned: KiCad sources, BOM, Gerber files
│   ├── kicad/
│   ├── bom/
│   └── gerber/
├── firmware/                 # Planned: ESP32 application
├── software/                 # Planned: ingestion and dashboard
│   ├── backend/
│   └── dashboard/
├── mechanical/               # Planned: enclosure CAD and drawings
├── documentation/            # Planned: datasheet, wiring and test reports
├── tests/                    # Planned: hardware and firmware validation
└── .github/workflows/        # Planned: CI and release checks
```

## Getting started

1. Add the final KiCad project and release BOM to `hardware/`.
2. Verify schematic/PCB consistency, ERC, DRC, footprints and protection networks.
3. Fabricate a prototype and verify the power rails under controlled bench conditions before attaching field sensors.
4. Confirm the released GPIO mapping and implement the device drivers.
5. Calibrate each sensor channel using suitable reference equipment.
6. Implement local logging, secure MQTT telemetry and the dashboard.
7. Complete documented electrical, EMC, mechanical and environmental validation before connecting to industrial equipment.

Do not energize or install an unvalidated prototype on live manufacturing equipment. Industrial power and sensor connections must be reviewed by qualified personnel.

## Development roadmap

| Milestone | Status |
| :--- | :--- |
| System concept and circuit design | Design stage complete |
| PCB layout and branding | Design stage complete |
| Enclosure and deployment visuals | Concept complete |
| Fabrication and assembly | Pending validation |
| Power and interfaces bring-up | Planned |
| Firmware and calibration | Planned |
| MQTT and dashboard integration | Planned |
| Pilot production-line trial | Planned |
| Documentation and industrial qualification | Planned |

## License and contributions

Developed by **FERNEX Dynamics**. No open-source license has been selected for this project. The repository owner should define licensing and permitted use before publishing hardware, firmware or other design files.

For engineering feedback, use the repository's issue tracker once available. Please distinguish reproducible test results from proposed features and concept illustrations.

---

<div align="center">
  <strong>FERNEX DYNAMICS</strong><br>
  <em>ReFormDAQ™ — Intelligent data acquisition for circular manufacturing.</em>
</div>

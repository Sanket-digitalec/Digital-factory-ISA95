# Digital Factory — ISA-95 Edge-to-Cloud Architecture & Multi-Dashboard Suite

[![ISA-95](https://img.shields.io/badge/Architecture-ISA--95%20%2F%20Purdue%20Model-0284c7.svg)](#)
[![Security](https://img.shields.io/badge/OT%20Security-IEC%2062443%20Zero--Trust-dc2626.svg)](#)
[![Edge](https://img.shields.io/badge/Industrial%20Edge-Litmus%20Edge%20%7C%20Node--RED%20%7C%20MQTT%20UNS-4f46e5.svg)](#)
[![Cloud](https://img.shields.io/badge/Cloud%20Platform-Azure%20IoT%20Hub%20%7C%20AssetNXT-0d9488.svg)](#)

An end-to-end **Industrial IoT (IIoT) & Smart Manufacturing reference architecture** and interactive **6-view web command center** designed for a manufacturing facility with **140+ connected shop-floor assets**.

The project demonstrates how legacy and modern heavy machining centers (**CNC, VTL, Deep Hole Drilling**) and welding systems (**Automatic SAW, Orbital TIG, Semi-Automatic MIG/TIG**) are securely integrated with **Azure IoT Hub (AssetNXT)**, **SAP ERP**, **QMS**, and **SAP PM** using an **Industrial DMZ (IDMZ)** and an ISA-95 **Unified Namespace (UNS)**.

---

## Live Interactive Demo (GitHub Pages)

Once you enable GitHub Pages on this repository (with `index.html` in the root), your live demo will be available at:
`https://<your-github-username>.github.io/<repository-name>/`

### Included Interactive Dashboards (`index.html`)
1. **Master ISA-95 Architecture & Closed-Loop Workflow:** Interactive Purdue Model diagram paired with a 6-step job lifecycle trace.
2. **Plant Executive OEE & SAP WIP Dashboard (Level 4):** Real-time plant OEE, Welding Arc-On Time %, and SAP Work Order / Material Heat Number tracking.
3. **Shop-Floor Machining & Welding Telemetry (Level 1 & 0):** Live parameter monitoring for **VTL**, **DHD** (high-pressure coolant & thrust force), **5-Axis CNC**, **Auto SAW**, **Orbital TIG**, and **Semi-Auto MIG** (Hall-Effect sensors).
4. **Litmus Edge UNS & OT Security Console (Level 3 IDMZ):** Live **MQTT UNS** broker throughput, **Node-RED JSON payload** inspector, and **IEC 62443** VLAN segmentation status.
5. **QMS & Digital Weld Data Sheet (WDS) Console:** Automated pass-by-pass heat input (`kJ/mm`) validation against **WPS tolerances** with interactive **NDT Quality Hold** clearance.
6. **Maintenance Entry & SAP PM Console:** Condition-based triggers (coolant pressure drop, spindle vibration) and an interactive form to log `PM01`/`PM02` breakdown tickets.

---

## Vertical ISA-95 Architecture Overview

| ISA-95 Level | Layer & Function | Systems & Hardware | Protocols & Standards | Security Boundary |
| :--- | :--- | :--- | :--- | :--- |
| **Level 4** | **Enterprise & Cloud** | **AssetNXT (Azure IoT Hub)**, **SAP ERP**, **QMS**, **SAP PM** | MQTT over TLS 1.3, SAP OData / REST, Azure Stream Analytics | Enterprise Zero-Trust, IAM, X.509 Certs |
| **Level 3** | **MOM / IDMZ & Edge UNS** | **Litmus Edge**, **Node-RED**, **MQTT Broker (UNS)**, **MES** | MQTT TLS 1.3, Port 8883 Outbound, Local Store & Forward | **Industrial DMZ (IDMZ)** — Zero inbound ports |
| **Level 2** | **Supervisory & Edge** | **Litmus DeviceHub**, Operator MES HMIs, Weld Data Monitors | OPC UA, MTConnect, Modbus TCP, EtherNet/IP | Manufacturing Control Zone |
| **Level 1 & 0** | **Shop Floor (140+ Assets)** | **CNC, VTL, DHD**, **Auto SAW/TIG**, **Semi-Auto MIG** + Hall Sensors & RFID | PROFINET, Siemens S7, Fanuc FOCAS, IO-Link, 4-20mA | **7 Isolated OT VLANs** (IEC 62443 Zones) |

---

## Sample Unified Namespace (UNS) Payload

```json
{
  "timestamp": "2026-12-19T09:30:18Z",
  "isa95_context": {
    "enterprise": "DemoCorp",
    "site": "SiteA",
    "area": "FabBay01",
    "asset_id": "SAW-BAY1-12"
  },
  "mes_sap_binding": {
    "sap_work_order": "WO-DEMO-001",
    "wip_serial": "VESSEL-DEMO-01",
    "heat_number": "HEAT-DEMO-01",
    "operator_id": "OP-DEMO-01",
    "wps_id": "WPS-DEMO-01",
    "wds_pass_no": 4
  },
  "telemetry": {
    "state": "ARC_ON",
    "current_amps": 580.2,
    "voltage_volts": 31.5,
    "heat_input_kj_mm": 2.44,
    "interpass_temp_c": 165.0
  },
  "governance": {
    "telemetry_valid": true,
    "wps_status": "PASS",
    "qms_ndt_hold": false,
    "sap_pm_alert": "NORMAL"
  }
}
```

---

## Repository Structure

```text
├── index.html                           # Interactive 6-Dashboard Web Application (GitHub Pages root)
├── flows/
│   └── litmus_nodered_uns_flow.json     # Litmus Edge / Node-RED UNS & WPS validation flow
├── schemas/
│   └── uns_telemetry_schemas.json       # Standardized ISA-95 JSON telemetry payload definitions
├── .gitignore
├── LICENSE
└── README.md                            # Project Documentation
```

---

## How to Run Locally or Host on GitHub Pages

1. **Run Locally:** Open `index.html` directly in any modern browser (zero external dependencies required).
2. **Import Node-RED Flow:** In Node-RED, use **Menu → Import** and select `flows/litmus_nodered_uns_flow.json`. Configure X.509/TLS credentials and API authentication before connecting to production endpoints.
3. **Publish Live on GitHub Pages:**
   - Upload all repository files to a public GitHub repository.
   - Go to **Settings → Pages → Build and deployment**.
   - Under **Branch**, select `main` and `/ (root)`, then click **Save**.

## Security & Reference Disclaimer

- **Lab / Reference Only:** `local_litmus_broker` (`127.0.0.1:1883`) is for local testing; production deployments must enforce TLS, X.509 certificates, and authenticated APIs.
- **Synthetic Data:** All plant/site names, asset IDs, work orders, operator IDs, and telemetry values in this repository are synthetic reference examples created for architectural demonstration.

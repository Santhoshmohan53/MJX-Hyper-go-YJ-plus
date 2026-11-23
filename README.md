# MJX Hyper Go YJ+ — BLE Actuator & Regulation Diagnostic Suite

This repository contains the reverse-engineered firmware analysis, decompilation reports, binary protocol specifications, real hardware GATT telemetry captures, and interactive diagnostic tools for the **MJX Hyper Go YJ+** RC vehicle regulation and motor control subsystem (`com.example.regulation`).

---

## 🏎️ Vehicle & Hardware Overview

* **Platform**: MJX Hyper Go YJ+ High-Performance RC Vehicle Platform
* **Subsystem**: Motor Drive, Steering Regulation & BLE Telemetry Control Unit
* **Target Peripheral Name**: `ESDM_375ACD`
* **Android Application**: `com.example.regulation` (Build `202610171614494769`)
* **Communication Interface**: Bluetooth Low Energy (BLE) GATT (Negotiated ATT MTU: 247 bytes)

---

## 📁 Repository Structure & File Manifest

```
MJX-Hyper-go-YJ-plus/
├── README.md                                  # Project overview, version ledger & quick start
├── PROTOCOL_SPEC.md                           # Reverse-engineered binary protocol & CRC-16 spec
├── .gitignore                                 # Git ignore rules for system/editor artifacts
├── apk/
│   └── com.example.regulation_20261017.apk    # Decompiled Android APK (12.85 MB)
├── reports/
│   └── jadx-report_v1.5.6.json                # JADX AST Report (8.84 MB, 61,125 methods, 8,444 classes)
├── telemetry_logs/
│   └── regulation-os-gatt-log_20261123.json   # Real hardware capture log from ESDM_375ACD (300 entries)
└── tools/
    └── regulationos_diagnostic_suite.html     # Interactive Diagnostic & Testing Suite (HTML5/SVG/Canvas)
```

---

## 🏷️ Artifacts & Version Ledger

| Component | File Path | Version / Build Tag | Description |
| :--- | :--- | :--- | :--- |
| **Android APK** | [`apk/com.example.regulation_20261017.apk`](apk/com.example.regulation_20261017.apk) | Build `202610171614494769` | Original package containing `com.example.regulation` |
| **Decompiler Report** | [`reports/jadx-report_v1.5.6.json`](reports/jadx-report_v1.5.6.json) | JADX `1.5.6-overproduction.1` | Complete AST method generation diagnostics |
| **GATT Session Log** | [`telemetry_logs/regulation-os-gatt-log_20261123.json`](telemetry_logs/regulation-os-gatt-log_20261123.json) | Exported `2026-11-23T01:03:53Z` | 300 telemetry events captured from `ESDM_375ACD` |
| **Diagnostic Suite** | [`tools/regulationos_diagnostic_suite.html`](tools/regulationos_diagnostic_suite.html) | RegulationOS v1.0 | Standalone diagnostic suite (ArcSeekBar, 60fps PID loop, Framer, FOTA) |
| **Protocol Spec** | [`PROTOCOL_SPEC.md`](PROTOCOL_SPEC.md) | Spec v1.0 | Complete byte breakdown (`u2([BIS)[B`), commands, and CRC-16 algorithm |

---

## ⚡ Quick Start: Running the Diagnostic Suite

Open [`tools/regulationos_diagnostic_suite.html`](tools/regulationos_diagnostic_suite.html) in any modern web browser (Google Chrome, Microsoft Edge, Mozilla Firefox):
1. **Interactive Actuator Dial**: Drag the **ArcSeekBar** or click angle presets (0° to 360°) to command target positions.
2. **PID Loop Tuning**: In Tab 2, adjust Proportional ($K_p$), Integral ($K_i$), Derivative ($K_d$), Saturation, and Damping with live step response simulation.
3. **Protocol Framer & Hex Inspector**: In Tab 3, view real-time compilation of frames using `u2([BIS)[B` and dispatch commands over simulated GATT or Web Bluetooth.
4. **FOTA Firmware Flasher**: In Tab 4, simulate Over-The-Air firmware updates across negotiated MTU chunk sizes.

---

## 🔒 Security & Safe Handling

All reverse-engineered binary structures, formulas, and checksum routines documented in this repository are intended for hardware maintenance, calibration, telemetry debugging, and authorized custom firmware development for the MJX Hyper Go YJ+ platform.

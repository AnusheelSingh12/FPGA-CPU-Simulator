# ⚡ 5-Stage Pipelined CPU Performance Dashboard

> A hardware-software co-design project demonstrating a 5-stage pipelined CPU implemented on the Tang Nano 20K FPGA with a real-time web dashboard for performance visualization using the Web Serial API.

---

# 🎥 Project Demonstration

> 🎬 YouTube demonstration will be added here.

---

# 📷 Dashboard Preview

## Main Dashboard

<p align="center">
  <img src="Images/Dashboard_Main.png" width="900">
</p>

---

## Live CPU Performance

<p align="center">
  <img src="Images/Dashboard_Live.png" width="900">
</p>

---

## CPU Performance Comparison

<p align="center">
  <img src="Images/Performance_Comparison.png" width="900">
</p>

---

## Real-Time Performance Graphs

<p align="center">
  <img src="Images/Performance_Graphs.png" width="900">
</p>

---

# 📖 Overview

This project implements a complete **5-stage pipelined processor** on the **Sipeed Tang Nano 20K FPGA** and visualizes its runtime performance through a modern web-based dashboard.

Unlike traditional FPGA projects that only display LEDs or UART output, this project streams live processor statistics over USB Serial to an interactive dashboard where CPU performance can be analyzed in real time.

The project combines **Digital Design**, **Computer Architecture**, **FPGA Development**, **Embedded Communication**, and **Frontend Visualization** into a complete engineering system.

---

# ✨ Features

- ⚡ 5-Stage Pipelined CPU
- 🖥 Single-Cycle CPU Comparison
- 📊 Live CPI Monitoring
- 🔀 Branch Misprediction Analysis
- 📈 Real-Time Performance Charts
- 🎛 Multiple CPU Scenarios
- 📡 USB Serial Communication
- 🌐 Web Serial API Dashboard
- 📉 Speedup Analysis
- 🎚 Adjustable Simulation Speed

---

# 🛠 Hardware Used

- Sipeed Tang Nano 20K FPGA
- Gowin FPGA
- USB Serial Interface

---

# 💻 Software Stack

## FPGA

- Verilog HDL
- Gowin IDE

## Embedded Communication

- UART
- USB Serial

## Dashboard

- HTML
- CSS
- JavaScript
- Chart.js
- Web Serial API

---

# 🏗 CPU Pipeline

```
Instruction Fetch (IF)
        │
        ▼
Instruction Decode (ID)
        │
        ▼
Execute (EX)
        │
        ▼
Memory Access (MEM)
        │
        ▼
Write Back (WB)
```

---

# ⚙️ Working Principle

1. Instructions execute through a five-stage pipeline.
2. Performance counters monitor execution.
3. Branch prediction statistics are collected.
4. UART transmits CPU metrics.
5. Web Serial API receives hardware data.
6. JavaScript updates the dashboard.
7. Charts display CPU performance in real time.

---

# 📊 Dashboard Metrics

The dashboard visualizes:

- Cycles Per Instruction (CPI)
- Instructions Executed
- Branch Mispredictions
- Misprediction Rate
- CPU Speedup
- Pipeline Performance
- Single-Cycle vs Pipeline Comparison

---

# 📂 Repository Structure

```text
FPGA-CPU-Simulator/
│
├── Firmware/
│
├── FPGA/
│
├── Frontend/
│
├── Documentation/
│
├── Images/
│
├── Videos/
│
└── README.md
```

---

# 📚 Skills Demonstrated

- Computer Architecture
- FPGA Design
- Verilog HDL
- Pipeline Architecture
- Hazard Analysis
- UART Communication
- Web Serial API
- JavaScript
- Performance Visualization
- Hardware–Software Co-Design
- Digital System Design
- Real-Time Dashboard Development

---

# 🔮 Future Improvements

- Cache Simulation
- Hazard Visualization
- Pipeline Register Animation
- Instruction Trace Viewer
- Memory Access Visualization
- Multi-Core Simulation
- RISC-V ISA Support

---

# 📚 Technologies

| Category | Technologies |
|----------|--------------|
| FPGA | Tang Nano 20K |
| HDL | Verilog |
| Communication | UART, USB Serial |
| Frontend | HTML, CSS, JavaScript |
| Charts | Chart.js |
| API | Web Serial API |

---

# ⭐ Project Status

**Completed** ✔️

This project is part of my Digital Systems and Computer Architecture portfolio and demonstrates FPGA implementation of a pipelined processor together with a real-time performance monitoring dashboard.

---

## 👨‍💻 Author

**Anusheel Singh**

Electronics and Communication Engineering

Embedded Systems • FPGA • Computer Architecture • Digital Design

⭐ If you found this project interesting, consider giving the repository a star.

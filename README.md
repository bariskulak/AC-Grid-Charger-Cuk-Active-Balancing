# AC-Grid-Charger-Cuk-Active-Balancing
MATLAB/Simulink model of a grid-connected Li-Ion battery charging system. Features an AC-DC rectification stage with input filtering for regulated charging and a Cuk converter-based active cell balancing topology to maximize battery efficiency
# AC-Grid-Charger-Cuk-Active-Balancing

## ⚡ Grid-Connected Simultaneous Charging & Cuk Active Balancing System (4S Li-Ion)

This repository hosts a comprehensive **MATLAB/Simulink** model designed for a **4S Li-Ion battery pack**. The system features a dual-function topology that performs **simultaneous charging** from an AC grid source while actively balancing the cells based on their State of Charge (SOC) using a **Cuk converter**.

---

### 🎯 Project Overview

In conventional Battery Management Systems (BMS), balancing is often passive (dissipating energy) or performed only during rest. This project demonstrates an **active balancing approach** that operates dynamically **during the AC charging phase**.

**Core Functionality:**
1.  **AC Grid Charging:** The system rectifies and filters the AC grid voltage to provide a stable DC charging current for the 4-cell series battery pack.
2.  **Simultaneous Balancing:** While charging, a Cuk converter-based active equalizer transfers energy from cells with higher SOC to cells with lower SOC.
3.  **Result:** All 4 cells reach the target 100% SOC simultaneously, preventing overcharging and maximizing pack capacity.

---

### ⚙️ System Topology & Parameters

The system is designed for a **4S (4-Series)** configuration with the following specifications:

| Parameter | Value | Description |
| :--- | :--- | :--- |
| **Battery Configuration** | 4S Li-Ion | 4 Cells in Series |
| **Nominal Cell Voltage** | **3.6 V** | Lithium-Ion Nominal Voltage |
| **Balancing Topology** | **Cuk Converter** | Non-dissipative energy transfer |
| **Control Logic** | **SOC-Based** | Transfers energy based on $\Delta SOC$ |
| **Input Source** | AC Grid | Rectified & Filtered to DC |
| **Balancing Type** | **Active** | Inductor/Capacitor energy transfer |

---

### 🧠 Control Logic (Balancing Algorithm)

The system uses a logic-based controller implemented in a MATLAB Function block to manage bidirectional energy flow. The algorithm compares the SOC of adjacent cells (Cell $n$ vs. Cell $n+1$) and directs the PWM signal to the appropriate switch:

* **Forward Transfer:** If $SOC_n > SOC_{n+1}$, switch $S_{odd}$ is activated to transfer energy from Cell $n$ to Cell $n+1$.
* **Reverse Transfer:** If $SOC_{n+1} > SOC_n$, switch $S_{even}$ is activated to transfer energy back to Cell $n$.
* **Idle:** If SOCs are equal (within tolerance), switches remain OFF.

---

### 💻 Installation & Usage

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/](https://github.com/)[bariskulak]/AC-Grid-Charger-Cuk-Active-Balancing.git
    ```
2.  **Run in MATLAB:**
    * Open `Cuk_Charger_Model.slx` in Simulink.
    * Run the simulation.
    * Observe the SOC graph to see balancing in action.

---

### 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Author:** [Baris Kulak]

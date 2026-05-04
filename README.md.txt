# Forksheet FET TCAD Simulation (NFET + PFET)

## 📌 Overview
This project presents the design and simulation of a **Forksheet Field Effect Transistor (FET)** using **Silvaco TCAD (Victory Device)**.  
Both **NFET and PFET structures** are modeled and analyzed to evaluate device performance.

The work includes:
- 3D device structure definition
- Electrical characterization (Id–Vgs, Id–Vds)
- Capacitance analysis (C–V)
- Performance metric extraction (Ion/Ioff, Subthreshold Swing)

---

## 🛠️ Tools Used
- Silvaco TCAD (Victory Device)
- ATLAS Solver
- TonyPlot

---

## 🧱 Device Structure
- 3D Forksheet architecture with dual channels
- High-k dielectric: **HfO₂**
- Spacer: **Si₃N₄**
- Substrate: Silicon
- Separate NFET and PFET regions defined

👉 Full simulation code available here:  
:contentReference[oaicite:0]{index=0}

---

## ⚡ Electrical Characteristics

### 🔹 Id–Vds (Output Characteristics)
- NFET shows typical saturation behavior
- PFET shows symmetric negative bias operation
- Proper channel formation observed

---

### 🔹 Id–Vgs (Transfer Characteristics)

#### ✅ NFET:
- Turn-on around ~0.3–0.4 V
- Strong inversion at higher Vgs

#### ✅ PFET:
- Turn-on at negative gate voltage (~ -0.3 V)
- Good control in subthreshold region

---

## 📊 Key Performance Metrics

### 🔹 NFET

| Parameter | Value |
|----------|------|
| Ion | ~ \(10^{-5}\) A |
| Ioff | ~ \(10^{-10}\) A |
| ON/OFF Ratio | ~ \(10^{4}\) |
| Subthreshold Swing | ~ **70 mV/dec** |

---

### 🔹 PFET

| Parameter | Value |
|----------|------|
| Ion | ~ \(1.6 \times 10^{-6}\) A |
| Ioff | ~ \(3 \times 10^{-13}\) A |
| ON/OFF Ratio | ~ \(10^{6.7}\) |
| Subthreshold Swing | ~ **100 mV/dec** |

---

## 📉 Capacitance Analysis (C–V)

- Gate-to-source capacitance analyzed for both NFET and PFET
- Shows expected transition:
  - Accumulation → Depletion → Inversion
- Confirms proper electrostatic control of Forksheet structure

---

## 📈 Threshold Voltage Analysis

- Threshold voltage increases with channel doping
- Matches theoretical MOS behavior

---

## 🔍 Key Observations

- PFET shows **better leakage control (lower Ioff)**
- NFET shows **better switching efficiency (lower SS)**
- Forksheet structure improves:
  - Electrostatic control
  - Channel confinement
  - Leakage reduction

---

## 🚀 Conclusion

The Forksheet FET demonstrates:
- High ON/OFF ratio (especially PFET ~10⁶)
- Good subthreshold behavior (~70–100 mV/dec)
- Strong potential for **advanced node scaling**

---

## 💡 Future Improvements
- Multi-fin / nanosheet variation
- Gate work function optimization
- Comparison with FinFET at same node
- DIBL extraction

---

## 👨‍💻 Author
Prashant Kumar  
B.Tech ECE (NIT)

---

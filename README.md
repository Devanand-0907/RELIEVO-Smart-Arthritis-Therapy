# RELIEVO - Smart Arthritis Therapy

![RELIEVO Startup Showcase Banner](images/banner.png)

> **Reimagining Arthritis Care Through Intelligent Therapy**
>
> *Portable • Personalized • Non-Invasive* — **Clinic-Grade Pain Relief at Home**

---

## 🌟 Executive Summary

**RELIEVO** is a portable, intelligent, non-invasive biomedical engineering solution designed to revolutionize arthritis pain management. By uniquely integrating **Interferential Therapy (IFT)** and **Shortwave Diathermy (SWD)** into a single compact, home-care device, RELIEVO enables patients—particularly the elderly—to receive clinic-grade electrotherapy and thermal treatment without the need for frequent, painful, and expensive hospital visits.

---

## 👥 Project Team & Support

* **Mentor**: Dr. K. Sakthisudhan (Professor / ECE)
* **Co-Team**:
  * **Devanand N** - *Project Lead & Embedded Systems Developer*
    * **Email**: [iamdevanandn0907@gmail.com](mailto:iamdevanandn0907@gmail.com)
    * **Focus**: Embedded systems design, IFT and SWD waveform control logic, firmware safety loops.
  * **Akash V** - *Biomedical Research & Hardware Engineer*
    * **Email**: [akashveeramuthu07@gmail.com](mailto:akashveeramuthu07@gmail.com)
    * **Portfolio**: [akashveeramuthu.vercel.app](https://akashveeramuthu.vercel.app)
    * **Focus**: IFT/SWD frequency parameters selection, sensor calibration, and biomedical research validation.
  * **J K Dakshata** - *Systems Design & Interface Engineer*
    * **Email**: [dakshata8610@gmail.com](mailto:dakshata8610@gmail.com)
    * **Focus**: Core hardware routing, user interface layout (OLED menu system), adaptive therapy controls.
  * **Christina Joyce J** - *Industrial CAD & Ergonomic Designer*
    * **Focus**: CAD modeling, ergonomic home-care enclosure design, 3D prototyping of flexible joint-fitting therapy pads.
  * **Gokul Midhun M N** - *Quality Assurance & Biomedical Safety Lead*
    * **Focus**: Temperature threshold safety testing, hardware-in-the-loop validation, and electrotherapy regulatory auditing.
* **Institutional Support**:
  * Dr. N. G. PiTECH R&D Cell
  * AICTE IDEA Lab
  * Dr. N. G. P. Makerspace Seed Fund Project

---

## ⚠️ The Problem

Arthritis is a massive global healthcare challenge affecting **over 350 million people worldwide** (including ~180 million in India alone).

* **Chronic Pain & Stiffness**: Patients suffer from severe joint pain, muscle stiffness, and significantly reduced mobility.
* **Drug Dependence**: Continuous reliance on painkillers exposes patients to serious long-term side effects.
* **High Healthcare Burden**: Frequent visits to physiotherapy clinics are time-consuming, expensive, and physically exhausting for elderly patients with limited mobility.
* **Bulky & Static Equipment**: Current medical devices offering IFT or SWD are bulky, expensive, and restricted to clinical settings.

---

## 💡 The RELIEVO Solution

RELIEVO bridges the gap between clinical effectiveness and home convenience.

| Aspect | Before RELIEVO | After RELIEVO |
| :--- | :--- | :--- |
| **Treatment Venue** | Frequent hospital/clinic visits required | Comfortable therapy at home, anytime |
| **Pain Management** | Heavy dependence on oral painkillers | Safe, drug-free electrical/thermal pain relief |
| **Equipment Size** | Bulky, non-portable clinical systems | Compact, lightweight, handheld device |
| **Care Model** | Standardized, non-adaptive treatment | Smart, personalized, AI-driven adaptive therapy |

### Key System Features
1. **Dual Therapy Integration**: Combines pain-modulating electrical waves (IFT) with deep-tissue thermal energy (SWD) in a single device.
2. **Smart Adaptive Engine**: Monitors patient pain feedback and adapts stimulation patterns for personalized care.
3. **Real-time Temperature Safety Monitoring**: Built-in sensors prevent overheating, ensuring complete safety during deep tissue heating.
4. **Ergonomic, Elderly-First Design**: Intuitive OLED display, tactile buttons, and comfortable wireless therapy pads.

---

## ⚙️ Innovation & Technology Stack

RELIEVO leverages modern embedded systems, smart sensors, and adaptive algorithms to deliver clinic-grade care.

```
       +-------------------------------------------------+
       |                  User Interface                 |
       |       (OLED Display + Control Buttons)          |
       +-----------------------+-------------------------+
                               |
                               v
       +-------------------------------------------------+
       |              Microcontroller System             |
       |             (Embedded ARM / Arduino)            |
       +-------+-------------------+-----------------+---+
               |                   |                 |
               v                   v                 v
       +---------------+   +---------------+   +-----------+
       |  IFT Circuit  |   |   SWD Unit    |   |  Temp &   |
       |    Module     |   | (Deep Tissue  |   |  Safety   |
       | (Pain Relief) |   |   Heating)    |   |  Sensors  |
       +---------------+   +---------------+   +-----------+
```

* **Microcontroller System**: Controls therapy modes, waveforms, frequencies, and safe treatment timers.
* **IFT Circuit Module**: Generates low-frequency electrical stimulation (blue waves) to block pain signals at the nerve level.
* **SWD Unit**: Generates high-frequency electromagnetic fields to induce deep-tissue heating (warm therapeutic energy), improving local blood circulation.
* **Smart Sensors**: Continuous temperature and skin contact feedback to dynamic safety shutdown circuits.
* **Data Storage & Personalization**: Locally registers treatment usage and patient feedback metrics to adjust therapy intensity adaptively over time.

---

## 📊 Business Model Canvas (BMC)

```mermaid
graph TD
    %% Customer Segments
    subgraph CS["👥 Customer Segments"]
        CS1["Elderly Arthritis Patients"]
        CS2["Physiotherapy Patients"]
        CS3["Caregivers & Families"]
    end

    %% Value Proposition
    subgraph VP["💎 Value Proposition"]
        VP1["Portable, non-invasive pain relief"]
        VP2["Clinic-grade therapy at home"]
        VP3["Affordable alternative to hospital visits"]
    end

    %% Channels
    subgraph CH["📢 Channels"]
        CH1["Online Platforms (Website/App)"]
        CH2["Hospitals & Clinics"]
        CH3["Medical Stores & Distributors"]
    end

    %% Customer Relationships
    subgraph CR["🤝 Customer Relationships"]
        CR1["Easy-to-use Interface for Elderly"]
        CR2["Reliable Customer Support"]
        CR3["Personalized Therapy Profiles"]
    end

    %% Revenue Streams
    subgraph RS["💰 Revenue Streams"]
        RS1["Device Sales (Direct & B2B)"]
        RS2["Maintenance & Service Plans"]
        RS3["App Subscriptions (Personalization Features)"]
    end

    %% Key Activities
    subgraph KA["⚙️ Key Activities"]
        KA1["Product Design & R&D"]
        KA2["Testing & Validation"]
        KA3["Marketing & Awareness"]
    end

    %% Key Resources
    subgraph KR["📦 Key Resources"]
        KR1["IFT + SWD Integrated Technology"]
        KR2["Patents & Intellectual Property"]
        KR3["Engineering & Medical Advisory Team"]
    end

    %% Key Partnerships
    subgraph KP["🤝 Key Partnerships"]
        KP1["Hospitals & Physiotherapy Clinics"]
        KP2["Component & Sensor Suppliers"]
        KP3["Healthcare Regulatory Bodies"]
    end

    %% Cost Structure
    subgraph CO["📉 Cost Structure"]
        CO1["Manufacturing & Quality Control"]
        CO2["Distribution & Logistics"]
        CO3["Marketing & Clinical Trials"]
    end
```

---

## 📈 Market Opportunity (TAM-SAM-SOM)

* **Total Addressable Market (TAM)**: Global pain management and electrotherapy devices market (comprising arthritis, chronic pain, and sports injuries).
* **Serviceable Addressable Market (SAM)**: Non-invasive home therapy devices integrating electrotherapy and thermal therapy (IFT + SWD).
* **Serviceable Obtainable Market (SOM)**: Initial focus on urban and semi-urban home users, local orthopedic clinics, and elderly care centers.

---

## 💰 Budget Breakdown

The project operates on a seed fund budget of **₹1,00,000 INR**:

| Expense Head | Amount (₹) | Justification / Description |
| :--- | :---: | :--- |
| **Hardware Components** | 50,000 | ARM/Arduino microcontrollers, IFT & SWD driver circuits, temperature sensors, medical electrodes, power supply, display. |
| **Software / Tools** | 12,000 | Simulation & design software (MATLAB/Simulink, KiCad/Eagle), embedded firmware programming environment. |
| **Fabrication / 3D Printing** | 18,000 | Enclosure prototype fabrication, custom therapy pad molds, 3D printing of ergonomic casing. |
| **Testing & Validation** | 12,000 | Output calibration, electrical safety verification, gel packs, and validation consumables. |
| **Misc. / Contingency** | 8,000 | Logistics, replacement parts, administrative documentation. |
| **TOTAL** | **₹1,00,000** | |

---

## 🗺️ 12-Month Project Roadmap

```mermaid
gantt
    title RELIEVO Project Timeline (12 Months)
    dateFormat  X
    axisFormat %m
    
    section R&D Phase
    Concept & Design Specs (Months 1-3)        :active, m1, 0, 3
    Hardware Assembly & Firmware (Months 3-5)    : m2, 3, 5
    
    section Testing Phase
    Safety & UI Optimization (Months 6-7)       : m3, 5, 7
    Pilot Study & User Feedback (Months 8-9)    : m4, 7, 9
    
    section Regulatory & Launch
    Patent Filing & Compliance (Months 5-10)     : m5, 4, 10
    Startup Setup & Manufacturing (Months 10-11) : m6, 9, 11
    Market Launch (Month 12)                    : m7, 11, 12
```

---

## 🌱 Impact & SDG Alignment

1. **Social Impact**:
   * Target support for **5,000–10,000 users** in the early deployment phase.
   * **40%–60% reduction** in patient therapy costs compared to hospital-based care.
   * Promotes independent living and pain reduction for elderly populations.
2. **SDG Target Alignment**:
   * **SDG 3**: Good Health and Well-being (accessible pain relief).
   * **SDG 9**: Industry, Innovation, and Infrastructure (biomedical IoT innovation).
   * **SDG 10**: Reduced Inequalities (affordable healthcare options for rural/semi-urban segments).

---

## 📄 Project Files
* Original Presentation: [RELIEVO.pdf](RELIEVO.pdf)
* Hardware Showcase Graphic: [banner.png](images/banner.png)

---
*© 2026 RELIEVO Project Team. Supported by Dr. N. G. PiTECH R&D Cell & AICTE IDEA Lab.*

# -Smart-Delay-Protection-Multi-Plug
I'm excited to share my Smart Delay Protection Multi-Plug project!  The main purpose of this project is to provide a time delay when the main electricity supply is restored.


# ⚡ Smart Delay Protection Multi-Plug

A Smart Delay Protection Multi-Plug designed to protect electronic devices from potential damage during sudden power restoration. The system introduces an automatic 10-second delay before supplying electricity to connected devices when the main power supply returns.

## 📌 Project Overview

Sudden power restoration after an electricity interruption can expose electronic equipment to voltage fluctuations and transient surges.

This project aims to reduce the risk of damage by introducing an automatic power-on delay system using an **NE555 Timer-Based Relay Module**.

When the electricity supply returns, the system waits for 10 seconds before activating the output sockets.

## 🎯 Project Objectives

- Protect electronic devices during power restoration.
- Introduce an automatic 10-second power-on delay.
- Automatically control the output power using a relay.
- Monitor input voltage using a digital voltage display.
- Indicate system status using LED indicators.
- Develop an affordable and practical electronic protection solution.

## ✨ Main Features

- ⚡ Automatic power restoration detection.
- ⏱️ Adjustable 10-second startup delay.
- 🔌 Automatic relay-based power switching.
- 📟 Digital voltage display.
- 💡 LED status indicators.
- 🔋 12V DC control power supply.
- 🔄 Automatic operation after power interruptions.
- 🔌 Multiple output sockets.

## 🛠️ Components Used

| Component | Purpose |
|---|---|
| NE555 HW-010 Delay Relay Module | Provides power-on delay |
| 12V DC, 3A Adapter | Supplies control circuit power |
| Relay | Controls output power |
| Digital Voltage Display | Displays input voltage |
| LED Indicators | Shows system status |
| Power ON/OFF Switch | Controls the system |
| Fuse | Input overcurrent protection |
| Extension Sockets | Supplies power to devices |
| Enclosure | Protects internal components |

## ⚙️ Working Principle

The system operates through the following steps:

1. **Power Failure:** When the main electricity supply is interrupted, the relay switches OFF and disconnects the output sockets.

2. **Power Restoration:** When electricity returns, the control circuit receives power from the 12V DC supply.

3. **Delay Activation:** The NE555 timer module starts its preset 10-second delay.

4. **Relay Activation:** After the delay period, the relay activates and connects COM to NO.

5. **Power Output:** Electricity is supplied to the output sockets.

6. **Continuous Operation:** The relay remains activated while the control supply is maintained.

7. **Next Power Interruption:** When the supply is lost, the relay switches OFF. The delay sequence starts again when power returns.

## 🔄 System Workflow

```text
       Main Power Supply
               |
               v
        Power Available?
               |
               v
        12V DC Supply
               |
               v
        NE555 Timer Module
               |
               v
         10-Second Delay
               |
               v
          Relay ON
               |
               v
        Output Sockets ON
               |
               v
       Continuous Operation
```

## 🏗️ System Design

The proposed system consists of three main sections:

**1. Power Supply Section**
- Receives the main AC power supply.
- Provides 12V DC to the control circuit.

**2. Control Section**
- Uses the NE555 timer module.
- Controls the 10-second delay.
- Activates the relay after the delay.

**3. Output and Monitoring Section**
- Provides controlled power to multiple sockets.
- Displays voltage information.
- Indicates operating status through LEDs.

## 🚀 Future Improvements

- Automatic overvoltage and undervoltage protection.
- LCD voltage and current monitoring.
- Microcontroller-based intelligent power management.
- Surge protection circuit.
- Individual socket control.
- Current monitoring and overload detection.

## 🎓 Project Purpose

This project demonstrates the practical application of electronic timers, relay control, power supply circuits, and electrical protection concepts.

It is developed as an educational electronics project to explore practical solutions for protecting household electronic equipment.

## 👨‍💻 Project Status

**Development Stage:** Prototype / Development

**Project Category:** Electronics and Electrical Protection

**Main Controller:** NE555 Timer IC

**Power Supply:** 12V DC

**Delay Time:** 10 Seconds

---

⚠️ **Safety Notice**

This project involves 230V AC mains electricity. Proper insulation, earthing, fuse protection, enclosure design, and correctly rated components are essential. All mains wiring and testing should be performed or inspected by a qualified person. The delay function alone does not guarantee protection against all voltage surges.

---

⭐ If you find this project interesting, feel free to explore and contribute!

**Developed as an Electronics Project.**

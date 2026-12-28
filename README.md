
<div align="center">

# Pathfinder

**The line follower robot by Nova Dynamix**

*Precision. Speed. Victory.*

[![Arduino](https://img.shields.io/badge/Arduino-Nano-00979D?logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![Built on](https://img.shields.io/badge/built%20on-ONECHIP%20Nano%20Shield-6A3FD6)](https://github.com/novadynamix-io/ONECHIP-nano-shield)
[![Website](https://img.shields.io/badge/buy-novadynamix.in-5124C9)](https://novadynamix.in)
[![Instagram](https://img.shields.io/badge/Instagram-nova__dynamix-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/nova_dynamix)

<img width="520" height="530" alt="pathfinder" src="https://github.com/user-attachments/assets/3eaa387d-85cd-4882-8ee5-7b278ba12574" />
</div>

---

## Table of Contents

- [Overview](#overview)
- [Buy or Build](#buy-or-build)
- [Features](#features)
- [Parts List](#parts-list)
- [Repository Structure](#repository-structure)
- [Build Guide](#build-guide)
- [Software Setup](#software-setup)
- [Live PID Tuning](#live-pid-tuning)
- [Final Run](#final-run)
- [Troubleshooting](#troubleshooting)

---

## Overview

**Pathfinder** is a fast line following robot that uses an 8-channel IR array and PID control. You can tune it from your phone over Bluetooth. It runs on the [ONECHIP Nano Shield](https://github.com/novadynamix-io/ONECHIP-nano-shield).

## Buy or Build

| | 📦 Buy the Kit | 🛠️ Build It Yourself |
|---|---|---|
| **Best for** | Getting on the track quickly | Learning every part of the build |
| **Parts** | All included | You buy them separately |
| **3D parts** | Chassis and brackets included | Print from the `STL` folder |
| **ONECHIP Nano Shield** | Included | Buy from [novadynamix.in](https://novadynamix.in) |
| **Code and library** | Free | Free |
| **Get it** | [**Buy on novadynamix.in →**](https://novadynamix.in) | [**Start the Build Guide →**](#build-guide) |

## Features

- ⚡ Smart PID tracking for sharp turns and speed
- 📱 Wireless live PID tuning with HC-05
- 🧠 ONECHIP Nano Shield as the brain
- 🔘 Built-in dual LEDs and push buttons
- 💻 Line following code and ONECHIP library

**With the ready kit:** fully assembled, plug-and-play, no soldering, and nothing else to buy.

## Parts List

These are all included in the kit. If you are building it yourself, buy or print them.

| Part | Qty | PATHFINDER Kit | For DIY builders |
|---|---|---|---|
| ONECHIP Nano Shield | 1 | Included in the kit | Buy from [novadynamix.in](https://novadynamix.in) |
| Arduino Nano | 1 | Included in the kit | Buy |
| TB6612FNG motor driver | 1 | Included in the kit | Buy |
| 5V buck converter | 1 | Included in the kit | Buy |
| HC-05 Bluetooth module | 1 | Included in the kit | Buy |
| 8-channel analog IR array | 1 | Included in the kit | Buy |
| Battery holder | 1 | Included in the kit | Buy |
| 3.7V Li-ion cell | 2 | Included in the kit | Buy |
| Jumper wires | 10 | Included in the kit | Buy |
| N20 motor, 600 RPM | 2 | Included in the kit | Buy |
| N20 wheels | 2 | Included in the kit | Buy |
| Castor wheel | 1 | Included in the kit | Buy |
| M3 nuts and bolts | 16 | Included in the kit | Buy |
| Robot chassis | 1 | Included in the kit | 3D print |
| Motor brackets | 2 | Included in the kit | 3D print |

> N20 motors often come without wires. If yours do, you will need to solder them.

## Repository Structure

```
├── images/                  # Photos
├── STL/                     # 3D printable parts
├── Sensor_reading/          # Test the IR array
├── PID_follower/            # Final line following code
└── Wireless_PID_Tuning/     # Tune PID over Bluetooth
```

The library is in the [ONECHIP Nano Shield repo](https://github.com/novadynamix-io/ONECHIP-nano-shield).

## Build Guide

*Bought the ready kit? Skip to [Software Setup](#software-setup).*

1. **Print** the chassis and motor brackets from the `STL` folder.
2. **Mount** the motors with the brackets, then push on the wheels.
3. **Fix** the castor wheel, IR array and battery holder to the chassis.
4. **Set up the shield** with the Nano, motor driver and buck converter. Follow the [ONECHIP manual](https://github.com/novadynamix-io/ONECHIP-nano-shield).
5. **Connect the IR array** outputs to `A0` to `A7`, in order, along with its power and ground.
6. **Connect the motors** to the motor terminals on the shield.
7. **Connect power** from the battery, after checking the + and − sides.

> ⚠️ Li-ion cells can catch fire if shorted or fitted the wrong way. Use a proper Li-ion charger.

## Software Setup

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Download `Onechip Nano Shield.zip` from the [ONECHIP repo](https://github.com/novadynamix-io/ONECHIP-nano-shield).
3. Go to **Sketch → Include Library → Add .ZIP Library** and select it.
4. Download this repo and open a sketch.
5. Select **Tools → Board → Arduino Nano** and your port.
6. **Remove the HC-05**, then click **Upload**.

> The HC-05 shares pins D0 and D1 with USB. If upload still fails, try **Tools → Processor → ATmega328P (Old Bootloader)**.

**Check your sensors:** upload `Sensor_reading`, open the Serial Monitor at **9600**, and move the line under each sensor. All 8 values should change clearly.

## Live PID Tuning

### Connect

1. Upload `Wireless_PID_Tuning` with the HC-05 removed.
2. Power off, plug in the HC-05, and power on.
3. Pair your phone with it (PIN is usually `1234` or `0000`).
4. Open **Serial Bluetooth Terminal** (Android) and set the line ending to **newline**.
5. Connect and send `?`.

### Commands

| Command | Meaning | Example |
|---|---|---|
| `P<value>` | Set Kp | `P0.03` |
| `I<value>` | Set Ki | `I0.01` |
| `D<value>` | Set Kd | `D0.01` |
| `S<value>` | Base speed (0 to 100) | `S40` |
| `T<value>` | Target position (middle is 3500) | `T3500` |
| `?` | Show all values | `?` |

### Tuning Steps

> The robot moves as soon as it is powered on. Keep it on the track or hold the wheels in the air.

1. **Start slow:** send `S40`, `I0`, `D0`, `P0.02`.
2. **Tune P:** increase if it misses turns. Decrease if it shakes.
3. **Tune D:** add `D0.01`, `D0.02` until shaking reduces. Lower it if movement gets jerky.
4. **Add speed:** try `S45`, `S50`, and adjust P and D again.
5. **Tune I only if needed:** if it stays off-center, try `I0.01`.
6. **Note your values.** The app shows only 2 decimal places.

## Final Run

Bluetooth values are **lost on power off**. Put your best values in `PID_follower`:

```cpp
int BASE_SPEED = 50;                 // your speed
Nova.pid.setting(0.02, 0.0, 0.01);   // your Kp, Ki, Kd
```

Remove the HC-05, upload, and race. 🏁

## Troubleshooting

| Problem | Try this |
|---|---|
| Upload error | Remove the HC-05 |
| Commands do nothing | Set line ending to newline, baud 9600 |
| Robot turns away from the line | Reverse the order: `{A7, A6, A5, A4, A3, A2, A1, A0}` |
| Robot goes backward | Swap the wires of both motors |
| Robot shakes a lot | Lower P or speed, or add a little D |
| Poor tracking | Run `Sensor_reading` and check all sensors |

---

<div align="center">

**Want it ready to race?** [Get the Pathfinder kit at novadynamix.in](https://novadynamix.in)

📸 [@nova_dynamix](https://www.instagram.com/nova_dynamix) · ✉️ novadynamixofficial@gmail.com

Built by **Nova Dynamix**

</div>

<img width="2000" height="1414" alt="LINE FOLLOWER BROCHURE (2)" src="https://github.com/user-attachments/assets/249b5cdf-c85b-4117-b733-5146876dc302" />






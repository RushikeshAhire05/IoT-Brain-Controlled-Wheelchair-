# IoT Based Brain Controlled Wheelchair Using BCI

## About This Project

Around 15 million people suffer from stroke every year globally, and many more live with conditions like spinal cord injury, ALS, and cerebral palsy — all of which can cause partial or full paralysis. Most of these people cannot use a joystick or button-based wheelchair controller. That's the problem we tried to solve.

We built a miniature wheelchair that is controlled entirely through brain signals, using a low-cost EEG headset and an Arduino UNO. No physical movement is needed from the user — just mental focus, eye blinks, and eye movement.

--

- Rushikesh Samadhan Ahire  
  

**College:** Sandip Institute of Engineering and Management, Nashik  
**Guide:** Prof. Amit Mishra  

---

## What is BCI?

Brain-Computer Interface (BCI) is a technology that reads electrical signals from the brain and converts them into commands for an external device. The concept was first introduced in the 1970s and has been growing rapidly — most of today's BCI research focuses on helping paralyzed patients control wheelchairs, prosthetics, and communication devices.

EEG (Electroencephalography) is the most common non-invasive way to capture brain signals. It requires no surgery — electrodes are simply placed on the scalp.

---

## How Our System Works

We used the **Neurosky MindWave / Brain Sense** headset. Unlike traditional EEG systems that use multiple electrodes and require conductive gel, this headset has just one dry-sensor electrode and transmits data wirelessly over Bluetooth. This makes it lightweight, affordable, and easy to use.

The user performs simple mental actions:

| User Action | Wheelchair Response |
|-------------|---------------------|
| Focus / Attention | Moves Forward |
| Eye Blink | Stops |
| Eye Movement | Moves in Reverse |

These signals go from the headset to a laptop via Bluetooth, where MATLAB processes them and maps them to motor commands. The commands are then sent to an Arduino UNO through USB, which controls the wheelchair motors via an H-Bridge circuit.

---

## System Flow

```
EEG Headset (Brain Sense / MindWave)---> Bluetooth---->Laptop / PC---->MATLAB (Signal Processing)---->USB----> Arduino UNO---> H-Bridge (L298N Motor Driver)
-----> DC Motors → Wheelchair moves
```

---

## Hardware Used

| Component                              |              Why We Used It                        |

| Brain Sense / Neurosky MindWave Mobile | Single-electrode EEG, no gel, wireless             |
| Arduino UNO                            | Low-cost microcontroller for motor control         |
| HC-05 Bluetooth Module                 | Communication between Arduino and laptop           |
| L298N H-Bridge Motor Driver            | Controls motor direction (forward/backward)        |
| 2 DC Motors (60 RPM)                   | Drive the wheelchair wheels                        |
| Aluminium Sheet Frame                  | Lightweight chassis we built ourselves             |
| Battery                                | Power supply                                       |

---

## Software Used

- **MATLAB** — for processing EEG signals and mapping them to control commands
- **Arduino IDE** — for writing motor control code on the Arduino

---

## What We Observed

We tested the system with multiple users. The wheelchair responded correctly in all tests — the signal values were consistent across different people. However, the response delay varied from person to person. The more a specific user trains with the headset, the faster and more accurate the responses become. This is a known characteristic of EEG-based BCI systems.

---

## Why EEG Over Other Methods?

There are invasive BCI methods that involve implanting electrodes directly into the brain — they give higher accuracy but carry surgical risks. We chose the non-invasive EEG approach because:
- No surgery or medical procedure needed
- Safe for everyday use
- The Neurosky headset makes it affordable and portable
- Good enough accuracy for basic wheelchair control

---

## Limitations

- Response delay varies by user and mental state
- Works best in a calm environment (noise can affect EEG readings)
- Currently only 3 commands (forward, stop, reverse) — turning not yet implemented
- Requires a laptop in the loop; not fully standalone yet

---

## Future Improvements

- Add left/right turning commands
- Remove the laptop dependency — process signals directly on the Arduino
- Add ultrasonic sensors to avoid obstacles automatically
- Explore AI-based signal classification for better accuracy
- Test on a full-size wheelchair

---

## Why This Matters

For a paralyzed person, independence means everything. Being able to move from one room to another without asking for help — that's what this project is about. BCI-based wheelchairs are already being researched in labs worldwide, but most solutions are expensive and not accessible to common people. Our goal was to show that a working prototype can be built with affordable hardware available to engineering students.

---

## License

MIT License — you're free to use, modify, or build on this. Just give credit.

---

## Acknowledgement

Thanks to Prof. Amit Mishra for guiding us throughout this project, and to Sandip Institute of Engineering and Management, Nashik for providing the resources to build and test this prototype.

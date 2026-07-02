IoT-Based Brain Controlled Miniature Wheelchair


Assistive Technology | Brain-Computer Interface | IoT | Arduino



A smart assistive wheelchair that enables individuals with paralysis or severe physical disabilities to control movement using brainwave signals (EEG). Built using Neurosky MindWave sensor, Arduino UNO, and IoT integration.


📌 Project Themes


Healthcare & Biotechnology
Internet of Things & Smart Devices



🎯 Objective


Design a system to operate a wheelchair entirely through brain signals
Develop a cost-effective assistive solution using Arduino UNO and affordable hardware
Build a customizable and scalable system using open-source platforms
Improve quality of life, independence, and safety for individuals with paralysis



How It Works

The system uses an EEG (Electroencephalogram) headset (Neurosky MindWave) to detect brainwave activity. These signals are transmitted via Bluetooth to an Arduino UNO microcontroller, which processes the data and sends commands to DC motor drivers (L298N) to control wheelchair movement.

EEG Channel Mapping

ChannelBrain RegionFunctionC3Motor CortexForward / BackwardC4Motor CortexLeft / RightFp1Frontal LobeSpeed AdjustmentFp2Frontal LobeDirection Adjustment

Wheelchair Commands

Command                        Signal
⬆️ Forward                Increased Beta (13–30 Hz) on C3
⬇️ Backward               Decreased Beta on C3
⬅️ Left                   Increased Alpha (8–12 Hz) on C4
➡️ Right                  Decreased Alpha on C4
🛑 Stop                   Increased SMR on C3/C4


Hardware Requirements

Component                              Purpose
Neurosky MindWave Mobile          EEG brainwave sensor
Arduino UNO 3                     Main microcontroller
HC-05 Bluetooth Module            Wireless communication
L298N H-Bridge Motor Driver       Motor control
DC Motors (x4)                    Wheelchair movement
12V Battery                       Power supply
Aluminium Frame                   Chassis
Wheels (x4)                       Mobility


Software Requirements

Arduino IDE
Tinkercad & Proteus 8 (Simulation)
ThinkGear Stream SDK (C/C++)
ThinkGear Connector for PC
MATLAB / Python
BCI Algorithm



System Architecture

[Neurosky EEG Headset]
        |
   (Bluetooth)
        |
  [Arduino UNO]
        |
 [L298N Motor Driver]
        |
[DC Motors → Wheelchair Movement]


Future Scope

 Add obstacle detection using ultrasonic sensors
 Integrate AI/ML for improved signal accuracy
 Develop a dedicated mobile app
 Voice + Brain hybrid control system
 GPS tracking for location monitoring
 Full IoT & Smart Home integration
 Medical-grade certification



Applications

Hospitals & Rehabilitation Centers
Smart Assistive Devices
Robotics Control Systems
Advanced Healthcare Technology



Expected Outcomes


Enable independent movement for paralyzed individuals
Provide a cost-effective open-source assistive solution
Serve as a research foundation for future healthcare robotics



👤 Developer

Rushikesh Ahire
Project: IoT-Based Brain Controlled Miniature Wheelchair
Domain: Healthcare Technology & IoT


📄 License

This project is open-source and available under the MIT License.



⭐ If you found this project helpful, please give it a star!

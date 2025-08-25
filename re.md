# BNO085_withVelocityControl Code Structure

## Overview

This project receives orientation data (Yaw, Pitch, Roll) via UDP and controls two Dynamixel motors (Pitch and Roll) using velocity control mode. The control for each axis runs in its own thread, using PID control, while the main thread handles UDP data reception.

---

## Main Components

- **UDP Receiver:**  
  Receives orientation data packets over UDP.

- **Dynamixel Motor Control:**  
  Controls two motors (Pitch and Roll) using the Dynamixel SDK.

- **Multithreading:**  
  Separate threads for pitch and roll control, each running a PID loop.

- **Signal Handling:**  
  Graceful shutdown on Ctrl+C.

---

## Mind Map / Flow

```
Main Program
│
├── UDP Receive Loop (Main Thread)
│     ├─ Receives UDP packets (up to sender's rate, e.g., 200 Hz)
│     ├─ Parses Yaw, AnglePitch, AngleRoll
│     └─ Updates shared variables:
│           ├─ latest_pitch
│           └─ latest_roll
│
├── Pitch Control Thread
│     ├─ Runs at ~60 Hz
│     ├─ Reads latest_pitch (with lock)
│     ├─ PID calculation for pitch
│     └─ Sends velocity command to PITCH_ID motor
│
├── Roll Control Thread
│     ├─ Runs at ~60 Hz
│     ├─ Reads latest_roll (with lock)
│     ├─ PID calculation for roll
│     └─ Sends velocity command to ROLL_ID motor
│
├── Shared Data
│     ├─ latest_pitch (protected by lock)
│     └─ latest_roll (protected by lock)
│
└── Signal Handler
      └─ Sets running = False on Ctrl+C (SIGINT) to stop all loops

[UDP Sender] --(UDP packets @ 200 Hz)--> [Main Thread: UDP Loop] --(latest_pitch/roll)--> [Pitch Thread @ 60 Hz]
                                                                                      └--> [Roll Thread @ 60 Hz]
```

---

## Key Points

- **UDP Data Rate vs. Control Rate:**  
  The UDP sender can send data faster than the control threads can process. Only the latest received values are used for control.

- **Thread Safety:**  
  Shared variables (`latest_pitch`, `latest_roll`) are protected by a threading lock.

- **Graceful Shutdown:**  
  Signal handler ensures all threads and hardware are safely stopped on exit.

---

## File: `BNO085_withVelocityControl.py`

- **UDP Setup:**  
  Listens on all interfaces, port 5005.

- **Dynamixel Setup:**  
  - Port: `COM7`
  - Baudrate: `57600`
  - Protocol: 2.0
  - Pitch ID: 1
  - Roll ID: 2

- **PID Parameters:**  
  - Pitch: `kpP`, `kiP`, `kdP`
  - Roll: `kpR`, `kiR`, `kdR`

- **Functions:**  
  - `enable_torque`, `disable_torque`, `write_velocity`, `set_operating_mode`
  - `pitch_control_thread`, `roll_control_thread`
  - `signal_handler`

- **Main Execution:**  
  - Sets up motors and threads
  - Receives UDP data and updates shared variables
  - Joins threads and cleans up on exit

---

## How to Use

1. **Run the script.**
2. **Send UDP packets** with three comma-separated floats: `Yaw,Pitch,Roll`.
3. **Motors will respond** to the latest Pitch and Roll values using PID velocity control.
4. **Press Ctrl+C** to exit safely.

---

## Notes

- Only the latest UDP data is used at each control cycle.
- Adjust PID parameters for your application.
- Make sure the correct COM port and motor IDs are set.

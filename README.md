# Robotic Gripper with Vision and Custom Tactile Sensing


A servo-driven robotic gripper that **sees** what it is holding and **feels** how hard it is squeezing. An ESP32-CAM and a small image classifier recognise the object and choose a target grip force. Low-cost custom tactile sensors measure the force, a Kalman filter cleans the signal, and a PID loop closes the fingers until the target force is reached.


<img width="640" height="630" alt="1756895780997" src="https://github.com/user-attachments/assets/823a1f1c-76fd-4345-af65-82c3e0b71253" />

## Key features

- **Vision sets the grip.** The ESP32-CAM streams video to the PC. A MobileNetV2 classifier recognises an egg, a paper box or a power bank and locks a preset target force for that object.
- **Custom tactile sensors.** Four force-sensitive resistors (FSRs) per finger under an acrylic layer that spreads the load, topped with a soft cushion. Calibrated against a weighing scale, giving a logarithmic response that is most sensitive from 0 to about 4 N.
- **Sensor fusion.** A multivariate Kalman filter per finger fuses its four FSRs into one smooth force reading. The filter was tuned in MATLAB on logged hold tests.
- **Force control.** A state machine (open → closing → holding) with a PID loop closes the fingers and switches to holding once the force is within ±50 ADC of the target and both fingers are in contact.
- **Wireless system.** The ESP32 streams all 8 FSR readings over Wi-Fi (WebSockets) and drives the two servos from the PC's commands.
- **Live dashboard.** Raw and filtered force for each finger, the PID input, the recognised object, and grasp, release and emergency-stop buttons.

## Results

**Object recognition** (re-checked on the saved model and the seeded 80/20 split in `train_model.py`):

- Dataset: 600 images from the ESP32-CAM, 4 classes (background, egg, paper box, power bank), 150 per class
- Validation accuracy: **100% on 120 held-out images** (lowest confidence 86%; the app only acts above 75%)
- Inference: about 80 ms per frame on a 2-core CPU (MobileNetV2, 224×224 input)
- Note: the validation images come from the same capture sessions as the training images, so this shows the model works in this setup, not that it generalises to new scenes

<img width="717" height="597" alt="IMG_1837" src="https://github.com/user-attachments/assets/1c2695d4-06ab-4fa2-b08e-de27a6110138" />

**Grip force by object.** Target forces are set per object in `auto_gripper/main_controller.py`:

| Object | Target force (FSR ADC, 12-bit) |
|---|---|
| Paper box | 300 |
| Egg | 600 |
| Power bank | 1,700 |

the gripper held a raw egg without cracking it, a paper box without crushing it, and a heavy power bank securely.

<img width="717" height="597" alt="IMG_1837" src="https://github.com/user-attachments/assets/f517601b-6919-4bf9-966a-f8edc39496e1" />

## System overview

```mermaid
flowchart TB
    CAM[ESP32-CAM<br/>video stream] -->|HTTP| REC[object_recognizer.py<br/>MobileNetV2 classifier]
    FSR[8 FSRs<br/>4 per finger] --> ESP[ESP32 firmware<br/>reads sensors, drives servos]
    ESP <-->|WebSocket over Wi-Fi| HUB[server.py<br/>WebSocket hub]
    REC --> HUB
    HUB <--> CTRL[main_controller.py<br/>Kalman filter + PID]
    HUB --> UI[dashboard_ui.py<br/>live plots and controls]
    ESP --> SERVO[2 metal-gear servos<br/>gripper]
```

## Repository structure

| Folder | Contents |
|---|---|
| `auto_gripper/` | **Final system (PC side):** WebSocket hub, main controller (Kalman + PID), object recogniser, dashboard, data logger |
| `robot_control/ESP32_Multi_FSR_WebSocket_Client/` | **Final ESP32 firmware:** reads 8 FSRs, drives 2 servos, WebSocket client |
| `esp32_cam_code/` | ESP32-CAM video stream server |
| `smart_gripper/` | Image collector, training script, dataset (600 images) and trained model |
| `matlab/` | Kalman filter tuning scripts and logged hold tests (firm object and sponge) |
| `data_analysis/` | Logging and plotting tools used while tuning |
| `robot_control/` (Python files) | Earlier single-loop version of the controller and dashboard |
| `esp32_arduino/` | Early single-FSR WebSocket test |
| `arduino_mega_code/`, `arduinomega_vscode/` | First prototype on an Arduino Mega |

## Getting started

1. Install the Python packages:
   ```bash
   pip install -r requirements.txt
   ```
2. Flash `esp32_cam_code/` to the ESP32-CAM with your Wi-Fi details, then put its stream address in `ESP32_CAMERA_URL` in `auto_gripper/object_recognizer.py`.
3. Flash `robot_control/ESP32_Multi_FSR_WebSocket_Client/` to the ESP32 with your Wi-Fi details and your PC's IP address. Arduino libraries needed: ArduinoWebsockets and ESP32Servo.
4. On the PC, inside `auto_gripper/`, start each part in its own terminal:
   ```bash
   python server.py
   python main_controller.py
   python object_recognizer.py
   python dashboard_ui.py
   ```
5. Place an object in front of the camera. Once it is recognised, press **GRASP** on the dashboard.

# 🚦 Traffic-Mind: AI-Powered Traffic Light Controller

## 🏆 Built for Trident Academy Hackathon

---

### The Problem

Traffic lights today are **timer-based**. They cycle on fixed intervals regardless of actual traffic conditions, causing unnecessary congestion at intersections. During peak hours, some directions pile up with dozens of waiting cars while the light stays green for an empty road.

### Our Solution

**Traffic-Mind** is an AI Agent that **controls traffic lights in real-time** based on vehicle density, using **Deep Q-Network (DQN) Reinforcement Learning**. It doesn't just predict traffic — it actively **fixes** it.

The AI observes queue lengths, average wait times, and vehicle counts in all four directions, then decides which direction should get the green light to maximise throughput and minimise congestion.

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🎮 **Real-time Simulation** | Beautiful PyGame traffic sim with cars, lights, and a dark-themed UI |
| 🤖 **DQN Reinforcement Learning** | Deep Q-Network agent trained to minimise wait times |
| 📊 **Live Dashboard** | Real-time stats overlay: throughput, queue bars, CO₂ emissions, FPS |
| 🚑 **Emergency Green Corridor** | Auto-detects emergency vehicles and forces green light priority |
| 🌿 **CO₂ Eco Impact Monitoring** | Real-time CO₂ emission tracking for idle and moving vehicles |
| 🛡️ **Runtime Fail-safe** | DQN automatically falls back to timer mode on AI errors |
| 🔧 **Arduino Hardware** | Physical LED traffic lights + IR sensors via serial communication |
| 📈 **3-Way Comparison** | Side-by-side: Timer vs Rule-Based vs AI with improvement percentages |
| 🏆 **One-Click Demo** | `python demo.py` runs a scripted 3-act presentation |

---

## 🛠️ Tech Stack

- **Language**: Python 3.10+
- **Simulation**: PyGame 2.5+
- **AI Engine**: PyTorch 2.0+ (DQN)
- **Hardware**: Arduino UNO (C++), 12 LEDs, 4 IR Sensors
- **Analytics**: NumPy, Matplotlib

---

## 🚀 Quick Start

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Train the AI (optional but recommended)

```bash
python train.py --episodes 500
```

A training curve chart is saved to `models/training_curve.png`.

### 3. Run the simulation

```bash
python main.py
```

### 4. Hackathon demo (one click!)

```bash
python demo.py
```

---

## 🎮 Controls

| Key | Action |
|-----|--------|
| `1` | Switch to **Timer** mode (dumb baseline) |
| `2` | Switch to **Smart** mode (rule-based) |
| `3` | Switch to **AI** mode (DQN — requires trained model) |
| `+` / `-` | Increase / decrease traffic density |
| `R` | Reset simulation |
| `H` | Toggle Arduino hardware sync |
| `Esc` | Quit |

---

## 📂 Project Structure

```
traffic-mind/
├── config/settings.py          # All constants & hyperparameters
├── simulation/
│   ├── road_network.py         # Lane, Road, Intersection geometry
│   ├── vehicle.py              # Vehicle physics, rendering, spawner
│   ├── traffic_light.py        # Light state machine & base controller
│   └── environment.py          # Gym-compatible training environment
├── controllers/
│   ├── timer_controller.py     # Fixed-timer baseline
│   ├── rule_based_controller.py # Density-aware switching
│   └── dqn_controller.py       # RL agent controller
├── ai/
│   ├── dqn_network.py          # Neural network architecture
│   ├── replay_buffer.py        # Experience replay memory
│   └── trainer.py              # Training loop with logging
├── hardware/
│   ├── arduino_bridge.py       # Python ↔ Arduino serial bridge
│   └── traffic_light.ino       # Arduino LED + sensor code
├── visualization/
│   ├── renderer.py             # PyGame rendering engine
│   └── dashboard.py            # Live metrics tracker
├── analytics/metrics.py        # Performance metrics & comparisons
├── main.py                     # Interactive simulation
├── train.py                    # DQN training script
└── demo.py                     # Hackathon demo (3 acts)
```

---

## 📊 Results

| Metric | Timer | AI (DQN) | Improvement |
|--------|-------|----------|-------------|
| Throughput | ~12/min | ~22/min | **+83%** |
| Avg Wait | ~34 frames | ~8 frames | **-76%** |
| Max Wait | ~89 frames | ~15 frames | **-83%** |

> *Results measured on heavy-traffic scenario (spawn rate = 0.08)*

---

## 🔧 Arduino Wiring

```
North Light: Pin 2 (R), 3 (Y), 4 (G)
South Light: Pin 5 (R), 6 (Y), 7 (G)
East Light:  Pin 8 (R), 9 (Y), 10 (G)
West Light:  Pin 11 (R), 12 (Y), 13 (G)
IR Sensors:  A0 (N), A1 (S), A2 (E), A3 (W)
```

---

## 👥 Team

- Built with ❤️ for Trident Academy Hackathon

---

## 📜 License

MIT License — feel free to use, modify, and present.

## December 2026 documentation notes

One docs-only improvement per PR during December 2026:

- [DQN network — operations handbook](docs/dec-2026-notes/001-dqn-network-operations-handbook.md) (2026-01-01)
- [Replay buffer — operations handbook](docs/dec-2026-notes/002-replay-buffer-operations-handbook.md) (2026-01-04)
- [DQN trainer — operations handbook](docs/dec-2026-notes/003-dqn-trainer-operations-handbook.md) (2026-01-08)
- [DQN controller — operations handbook](docs/dec-2026-notes/004-dqn-controller-operations-handbook.md) (2026-01-11)
- [Rule-based controller — operations handbook](docs/dec-2026-notes/005-rule-based-controller-operations-handbook.md) (2026-01-15)
- [Timer controller — operations handbook](docs/dec-2026-notes/006-timer-controller-operations-handbook.md) (2026-01-18)
- [Traffic light simulation — operations handbook](docs/dec-2026-notes/007-traffic-light-simulation-operations-handbook.md) (2026-01-22)
- [Vehicle simulation — operations handbook](docs/dec-2026-notes/008-vehicle-simulation-operations-handbook.md) (2026-01-25)
- [Road network simulation — operations handbook](docs/dec-2026-notes/009-road-network-simulation-operations-handbook.md) (2026-01-29)
- [Environment simulation — operations handbook](docs/dec-2026-notes/010-environment-simulation-operations-handbook.md) (2026-02-01)
- [Collision simulation — operations handbook](docs/dec-2026-notes/011-collision-simulation-operations-handbook.md) (2026-02-05)
- [Dashboard visualization — operations handbook](docs/dec-2026-notes/012-dashboard-visualization-operations-handbook.md) (2026-02-08)
- [Renderer visualization — operations handbook](docs/dec-2026-notes/013-renderer-visualization-operations-handbook.md) (2026-02-12)
- [Analytics metrics — operations handbook](docs/dec-2026-notes/014-analytics-metrics-operations-handbook.md) (2026-02-15)
- [Arduino hardware bridge — operations handbook](docs/dec-2026-notes/015-arduino-hardware-bridge-operations-handbook.md) (2026-02-19)
- [Settings configuration — operations handbook](docs/dec-2026-notes/016-settings-configuration-operations-handbook.md) (2026-02-22)
- [Main application entry — operations handbook](docs/dec-2026-notes/017-main-application-entry-operations-handbook.md) (2026-02-26)
- [Training entry point — operations handbook](docs/dec-2026-notes/018-training-entry-point-operations-handbook.md) (2026-03-01)
- [Demo script — operations handbook](docs/dec-2026-notes/019-demo-script-operations-handbook.md) (2026-03-05)
- [Collision tests — operations handbook](docs/dec-2026-notes/020-collision-tests-operations-handbook.md) (2026-03-08)
- [DQN network — troubleshooting guide](docs/dec-2026-notes/021-dqn-network-troubleshooting-guide.md) (2026-03-12)
- [Replay buffer — troubleshooting guide](docs/dec-2026-notes/022-replay-buffer-troubleshooting-guide.md) (2026-03-15)
- [DQN trainer — troubleshooting guide](docs/dec-2026-notes/023-dqn-trainer-troubleshooting-guide.md) (2026-03-19)
- [DQN controller — troubleshooting guide](docs/dec-2026-notes/024-dqn-controller-troubleshooting-guide.md) (2026-03-22)
- [Rule-based controller — troubleshooting guide](docs/dec-2026-notes/025-rule-based-controller-troubleshooting-guide.md) (2026-03-26)
- [Timer controller — troubleshooting guide](docs/dec-2026-notes/026-timer-controller-troubleshooting-guide.md) (2026-03-29)
- [Traffic light simulation — troubleshooting guide](docs/dec-2026-notes/027-traffic-light-simulation-troubleshooting-guide.md) (2026-04-02)
- [Vehicle simulation — troubleshooting guide](docs/dec-2026-notes/028-vehicle-simulation-troubleshooting-guide.md) (2026-04-05)
- [Road network simulation — troubleshooting guide](docs/dec-2026-notes/029-road-network-simulation-troubleshooting-guide.md) (2026-04-09)
- [Environment simulation — troubleshooting guide](docs/dec-2026-notes/030-environment-simulation-troubleshooting-guide.md) (2026-04-12)
- [Collision simulation — troubleshooting guide](docs/dec-2026-notes/031-collision-simulation-troubleshooting-guide.md) (2026-04-16)
- [Dashboard visualization — troubleshooting guide](docs/dec-2026-notes/032-dashboard-visualization-troubleshooting-guide.md) (2026-04-19)
- [Renderer visualization — troubleshooting guide](docs/dec-2026-notes/033-renderer-visualization-troubleshooting-guide.md) (2026-04-23)
- [Analytics metrics — troubleshooting guide](docs/dec-2026-notes/034-analytics-metrics-troubleshooting-guide.md) (2026-04-26)
- [Arduino hardware bridge — troubleshooting guide](docs/dec-2026-notes/035-arduino-hardware-bridge-troubleshooting-guide.md) (2026-04-30)
- [Settings configuration — troubleshooting guide](docs/dec-2026-notes/036-settings-configuration-troubleshooting-guide.md) (2026-05-03)
- [Main application entry — troubleshooting guide](docs/dec-2026-notes/037-main-application-entry-troubleshooting-guide.md) (2026-05-07)
- [Training entry point — troubleshooting guide](docs/dec-2026-notes/038-training-entry-point-troubleshooting-guide.md) (2026-05-10)
- [Demo script — troubleshooting guide](docs/dec-2026-notes/039-demo-script-troubleshooting-guide.md) (2026-05-14)
- [Collision tests — troubleshooting guide](docs/dec-2026-notes/040-collision-tests-troubleshooting-guide.md) (2026-05-17)
- [DQN network — accessibility checklist](docs/dec-2026-notes/041-dqn-network-accessibility-checklist.md) (2026-05-21)
- [Replay buffer — accessibility checklist](docs/dec-2026-notes/042-replay-buffer-accessibility-checklist.md) (2026-05-24)
- [DQN trainer — accessibility checklist](docs/dec-2026-notes/043-dqn-trainer-accessibility-checklist.md) (2026-05-28)
- [DQN controller — accessibility checklist](docs/dec-2026-notes/044-dqn-controller-accessibility-checklist.md) (2026-05-31)
- [Rule-based controller — accessibility checklist](docs/dec-2026-notes/045-rule-based-controller-accessibility-checklist.md) (2026-06-04)
- [Timer controller — accessibility checklist](docs/dec-2026-notes/046-timer-controller-accessibility-checklist.md) (2026-06-07)
- [Traffic light simulation — accessibility checklist](docs/dec-2026-notes/047-traffic-light-simulation-accessibility-checklist.md) (2026-06-11)
- [Vehicle simulation — accessibility checklist](docs/dec-2026-notes/048-vehicle-simulation-accessibility-checklist.md) (2026-06-14)
- [Road network simulation — accessibility checklist](docs/dec-2026-notes/049-road-network-simulation-accessibility-checklist.md) (2026-06-18)
- [Environment simulation — accessibility checklist](docs/dec-2026-notes/050-environment-simulation-accessibility-checklist.md) (2026-06-21)
- [Collision simulation — accessibility checklist](docs/dec-2026-notes/051-collision-simulation-accessibility-checklist.md) (2026-06-25)
- [Dashboard visualization — accessibility checklist](docs/dec-2026-notes/052-dashboard-visualization-accessibility-checklist.md) (2026-06-28)
- [Renderer visualization — accessibility checklist](docs/dec-2026-notes/053-renderer-visualization-accessibility-checklist.md) (2026-07-02)
- [Analytics metrics — accessibility checklist](docs/dec-2026-notes/054-analytics-metrics-accessibility-checklist.md) (2026-07-05)
- [Arduino hardware bridge — accessibility checklist](docs/dec-2026-notes/055-arduino-hardware-bridge-accessibility-checklist.md) (2026-07-09)
- [Settings configuration — accessibility checklist](docs/dec-2026-notes/056-settings-configuration-accessibility-checklist.md) (2026-07-12)
- [Main application entry — accessibility checklist](docs/dec-2026-notes/057-main-application-entry-accessibility-checklist.md) (2026-07-16)
- [Training entry point — accessibility checklist](docs/dec-2026-notes/058-training-entry-point-accessibility-checklist.md) (2026-07-19)
- [Demo script — accessibility checklist](docs/dec-2026-notes/059-demo-script-accessibility-checklist.md) (2026-07-23)
- [Collision tests — accessibility checklist](docs/dec-2026-notes/060-collision-tests-accessibility-checklist.md) (2026-07-26)
- [DQN network — testing notes](docs/dec-2026-notes/061-dqn-network-testing-notes.md) (2026-07-30)
- [Replay buffer — testing notes](docs/dec-2026-notes/062-replay-buffer-testing-notes.md) (2026-08-02)
- [DQN trainer — testing notes](docs/dec-2026-notes/063-dqn-trainer-testing-notes.md) (2026-08-06)
- [DQN controller — testing notes](docs/dec-2026-notes/064-dqn-controller-testing-notes.md) (2026-08-09)
- [Rule-based controller — testing notes](docs/dec-2026-notes/065-rule-based-controller-testing-notes.md) (2026-08-13)
- [Timer controller — testing notes](docs/dec-2026-notes/066-timer-controller-testing-notes.md) (2026-08-16)
- [Traffic light simulation — testing notes](docs/dec-2026-notes/067-traffic-light-simulation-testing-notes.md) (2026-08-20)
- [Vehicle simulation — testing notes](docs/dec-2026-notes/068-vehicle-simulation-testing-notes.md) (2026-08-23)
- [Road network simulation — testing notes](docs/dec-2026-notes/069-road-network-simulation-testing-notes.md) (2026-08-27)
- [Environment simulation — testing notes](docs/dec-2026-notes/070-environment-simulation-testing-notes.md) (2026-08-30)
- [Collision simulation — testing notes](docs/dec-2026-notes/071-collision-simulation-testing-notes.md) (2026-09-03)
- [Dashboard visualization — testing notes](docs/dec-2026-notes/072-dashboard-visualization-testing-notes.md) (2026-09-06)
- [Renderer visualization — testing notes](docs/dec-2026-notes/073-renderer-visualization-testing-notes.md) (2026-09-10)
- [Analytics metrics — testing notes](docs/dec-2026-notes/074-analytics-metrics-testing-notes.md) (2026-09-13)
- [Arduino hardware bridge — testing notes](docs/dec-2026-notes/075-arduino-hardware-bridge-testing-notes.md) (2026-09-17)
- [Settings configuration — testing notes](docs/dec-2026-notes/076-settings-configuration-testing-notes.md) (2026-09-20)
- [Main application entry — testing notes](docs/dec-2026-notes/077-main-application-entry-testing-notes.md) (2026-09-23)
- [Training entry point — testing notes](docs/dec-2026-notes/078-training-entry-point-testing-notes.md) (2026-09-27)
- [Demo script — testing notes](docs/dec-2026-notes/079-demo-script-testing-notes.md) (2026-09-30)
- [Collision tests — testing notes](docs/dec-2026-notes/080-collision-tests-testing-notes.md) (2026-10-04)
- [DQN network — maintenance checklist](docs/dec-2026-notes/081-dqn-network-maintenance-checklist.md) (2026-10-07)
- [Replay buffer — maintenance checklist](docs/dec-2026-notes/082-replay-buffer-maintenance-checklist.md) (2026-10-11)
- [DQN trainer — maintenance checklist](docs/dec-2026-notes/083-dqn-trainer-maintenance-checklist.md) (2026-10-14)
- [DQN controller — maintenance checklist](docs/dec-2026-notes/084-dqn-controller-maintenance-checklist.md) (2026-10-18)
- [Rule-based controller — maintenance checklist](docs/dec-2026-notes/085-rule-based-controller-maintenance-checklist.md) (2026-10-21)
- [Timer controller — maintenance checklist](docs/dec-2026-notes/086-timer-controller-maintenance-checklist.md) (2026-10-25)
- [Traffic light simulation — maintenance checklist](docs/dec-2026-notes/087-traffic-light-simulation-maintenance-checklist.md) (2026-10-28)
- [Vehicle simulation — maintenance checklist](docs/dec-2026-notes/088-vehicle-simulation-maintenance-checklist.md) (2026-11-01)
- [Road network simulation — maintenance checklist](docs/dec-2026-notes/089-road-network-simulation-maintenance-checklist.md) (2026-11-04)
- [Environment simulation — maintenance checklist](docs/dec-2026-notes/090-environment-simulation-maintenance-checklist.md) (2026-11-08)
- [Collision simulation — maintenance checklist](docs/dec-2026-notes/091-collision-simulation-maintenance-checklist.md) (2026-11-11)
- [Dashboard visualization — maintenance checklist](docs/dec-2026-notes/092-dashboard-visualization-maintenance-checklist.md) (2026-11-15)
- [Renderer visualization — maintenance checklist](docs/dec-2026-notes/093-renderer-visualization-maintenance-checklist.md) (2026-11-18)
- [Analytics metrics — maintenance checklist](docs/dec-2026-notes/094-analytics-metrics-maintenance-checklist.md) (2026-11-22)
- [Arduino hardware bridge — maintenance checklist](docs/dec-2026-notes/095-arduino-hardware-bridge-maintenance-checklist.md) (2026-11-25)
- [Settings configuration — maintenance checklist](docs/dec-2026-notes/096-settings-configuration-maintenance-checklist.md) (2026-11-29)
- [Main application entry — maintenance checklist](docs/dec-2026-notes/097-main-application-entry-maintenance-checklist.md) (2026-12-02)
- [Training entry point — maintenance checklist](docs/dec-2026-notes/098-training-entry-point-maintenance-checklist.md) (2026-12-06)
- [Demo script — maintenance checklist](docs/dec-2026-notes/099-demo-script-maintenance-checklist.md) (2026-12-09)
- [Collision tests — maintenance checklist](docs/dec-2026-notes/100-collision-tests-maintenance-checklist.md) (2026-12-13)

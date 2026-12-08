# 🎓 CampusMind AI

### Multi-Agent Campus Timetabling System built in Java

CampusMind AI is a desktop application that automatically creates conflict-free university timetables. It uses a **multi-agent scheduling engine** where specialised agents propose, negotiate and agree on room and time slots, and compares the result against a simple greedy baseline.

![Java](https://img.shields.io/badge/Java-17%2B-orange)
![SQLite](https://img.shields.io/badge/Database-SQLite-blue)
![Swing](https://img.shields.io/badge/UI-Java%20Swing-informational)
![No Internet](https://img.shields.io/badge/Internet-not%20required-success)

No Python, no external AI service and no internet connection are needed. Everything runs locally.

---

## 👥 Team Members

| # | Name |
|---|------|
| 1 | **Nasir Ali** |
| 2 | **Aliza Solangi** |
| 3 | **Faiza Memon** |

---

## 📸 Screenshots

| Dashboard | Data Management |
|---|---|
| ![Dashboard](docs/screenshots/1dash.png) | ![Data Management](docs/screenshots/2data.png) |

| Schedule View | Agent Simulation Lab |
|---|---|
| ![Schedule View](docs/screenshots/3schedule.png) | ![Simulation Lab](docs/screenshots/4lab.png) |

| Scenario Manager | Research Lab |
|---|---|
| ![Scenario Manager](docs/screenshots/5scenario.png) | ![Research Lab](docs/screenshots/6research.png) |

| Settings |
|---|
| ![Settings](docs/screenshots/7settings.png) |

---

## ✨ Features

- **Two scheduling algorithms:** greedy baseline vs. multi-agent negotiation
- **Independent validator** that checks capacity, equipment, availability and double booking of rooms, instructors and student groups
- **Three scenarios:** S1 normal, S2 resource shortage, S3 dynamic disruption
- **Disruption simulation:** room closure or instructor unavailability, with automatic repair and recovery metrics
- **Research Lab:** run both algorithms 1 to 20 times and compare results in charts and tables
- **Agent Simulation Lab:** see every proposal, response and decision made by each agent
- **CSV import / export** for courses, rooms, instructors, schedules and experiment runs
- **Local HTTP JSON API** (`127.0.0.1` only)
- **6 colour themes** (default: Slate & Gold)
- **SQLite storage** of all runs, metrics and agent events

---

## 🏗️ Architecture

```
Swing desktop UI --HTTP/JSON (127.0.0.1:8765)--> API server --> Service --> Engine (agents, validator) --> SQLite
```

---

## 🚀 Getting Started

### Requirements
- **Java 17 or newer** (JRE to run, JDK to build)
- The SQLite driver is already included in `lib/`

### Run

| What | Windows | Linux / Mac |
|---|---|---|
| Open the app (engine + API + window) | `run.bat` | `sh run.sh` |
| Engine + API only, no window | `run-server.bat` | `sh run-server.sh` |
| Window only, connect to a running engine | `java -jar CampusMindAI.jar --api http://127.0.0.1:8765` | same |
| Rebuild the JAR | `build.bat` | `sh build.sh` |
| Run the tests | `test.bat` | `sh test.sh` |

**Options:** `--port N` (default `8765`) and `--db FILE` (default `data/campusmind.db`).

> Keep the `lib` folder next to `CampusMindAI.jar`.

### First steps
1. **Dashboard** → **Load Sample Data**
2. **Schedule View** → **Generate Schedule**
3. **Research Lab** → **Run Comparison**

---

## 🖥️ Screens

| Screen | What you can do |
|---|---|
| Dashboard | Counts, latest run quality, recent runs, baseline vs multi-agent chart |
| Data Management | Add / edit / delete courses, rooms, instructors; import and export CSV; load sample data; validate data |
| Schedule View | Choose scenario and algorithm, generate, view weekly timetable (all / room / group / instructor), see unscheduled courses with reasons, export CSV, simulate a disruption |
| Agent Simulation Lab | Every agent proposal, response and decision of a run, with filters |
| Scenario Manager | Create / edit / delete scenarios, set seed, weights and iteration limit |
| Research Lab | Compare both algorithms over repeated runs, history of stored runs, export all runs |
| Settings | API address, utility weights, iteration limit, colour theme |

---

## 🧠 How the Scheduler Works

### Baseline (Greedy)
Courses are taken in input order and each gets the first feasible option (earliest slot, first room in the list). No negotiation.

### Multi-Agent

| Agent | Role |
|---|---|
| **DemandAgent** | Orders courses (most constrained first) and scores time preference (T) |
| **RoomAgent** | Offers rooms with enough capacity and equipment; scores capacity fit (C) and resource fit (R) |
| **SchedulingAgent** | Generates conflict-free room/time proposals and measures the gap penalty (P) |
| **EnergyAgent** | Estimates a relative energy cost (E) from room power factors and duration |
| **CoordinatorAgent** | Scores proposals, commits the best one, and negotiates when a course has no feasible option |

**Utility score:**

```
U = w1*C + w2*T + w3*R - w4*E - w5*P        (default weights: 1, 1, 1, 0.5, 1)
```

When a course has no feasible slot, the Coordinator asks one blocking course to move, and commits both only if that course finds a new place.

### Validator
Works independently of the schedulers and the utility score. It rebuilds all bookings from the assignment list and checks every constraint. A run is **valid** only if there are **0 violations**.

---

## 🔌 HTTP API

Base URL: `http://127.0.0.1:8765`. Errors use `{"error": {"code": "...", "message": "..."}}`.

```
GET  /health                        GET/PUT /settings               GET /time-slots     GET /dashboard
GET/POST /courses|rooms|instructors GET/PUT/DELETE /courses|rooms|instructors/{id}
POST /dataset/sample {size,seed}    GET /dataset/validate           POST /import/{entity} {csv}
GET  /export/dataset/{entity}       GET /export/schedule/{run}      GET /export/experiments
GET/POST /scenarios                 DELETE /scenarios/{id}
POST /schedule/generate {scenario_id, algorithm, config?}           POST /schedule/validate {run_id}
POST /simulation/disruption {run_id, disruption{type,target_id,scope}, algorithm?}
POST /experiments/compare {scenario_id, repeats}
GET  /experiments               GET /experiments/{id}           GET /experiments/{id}/events
```

`algorithm` is either `baseline_greedy` or `multi_agent`.

```bash
curl -X POST http://127.0.0.1:8765/schedule/generate \
  -d '{"scenario_id":"sample_normal","algorithm":"multi_agent"}'
```

---

## 🗄️ Data

- SQLite file `data/campusmind.db` is created on first start
- Every run stores scenario, algorithm, configuration, seed, timestamp, metrics, validation result, assignments and agent events
- Sample data is fully synthetic (made-up names, courses and rooms)
- Time slots: fixed grid of **5 days × 6 periods** of 90 minutes
- CSV formats are described in `sample-data/README.txt`

---

## 📁 Project Structure

```
CampusMindAI/
├── src/campusmind/
│   ├── Main.java, Engine.java     launcher, engine start-up
│   ├── model/Model.java           entities, problem snapshot, scenario, disruption
│   ├── engine/                    Agents, GreedyScheduler, MultiAgentScheduler,
│   │                              Validator, Runner, SampleData, DataValidator, Config
│   ├── store/Database.java        SQLite access
│   ├── service/CampusService.java application logic
│   ├── api/                       ApiServer, ApiClient, ApiError
│   ├── util/                      Json, Csv (no external libraries)
│   └── ui/                        Swing screens and design system
├── test/campusmind/Tests.java     self-checking tests
├── sample-data/                   example CSV files
├── docs/screenshots/              application screenshots
├── lib/sqlite-jdbc.jar            SQLite driver
└── CampusMindAI.jar               prebuilt application
```

---

## 🛠️ Tech Stack

- **Language:** Java 17
- **UI:** Java Swing
- **API:** JDK built-in `HttpServer` (JSON)
- **Database:** SQLite (`sqlite-jdbc`)
- **External libraries:** none apart from the SQLite driver

---

## 📄 License

This project was developed as an academic group project. Add a license here if you plan to publish it publicly.

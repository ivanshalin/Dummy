# 🚚 Last-Mile Delivery Route Optimization with GA, ACO, and Hybrid Metaheuristics

This project tackles the **Last-Mile Delivery Optimization Problem with Time Windows (VRPTW)** using three powerful metaheuristics:
- 🔬 **Genetic Algorithm (GA)**
- 🐜 **Ant Colony Optimization (ACO)**
- 🧬 **Hybrid GA + ACO Approach**

Unlike traditional models that assume straight-line (Euclidean) distances, this project leverages real-world **road network data** via OSRM and integrates **dynamic cost modeling** to simulate real delivery conditions.

---

## 🎥 Demo

📎 [View Demo Videos and Plots](https://drive.google.com/drive/folders/11TQrXs2EIc7Y5X8z0tLamWIgNhJUQDlc?usp=sharing)

---

## 🧠 Features

- ✅ Real-world routing with **OSRM** (Open Source Routing Machine)
- ⏰ Time window and penalty-aware **cost modeling**
- 📊 Interactive **Streamlit dashboard** with:
  - Route maps
  - Ant-style animations
  - Generation-wise convergence plots
- 🧪 Benchmarking with **Solomon VRPTW datasets**
- 📈 Built-in evaluation and visual reports (CSV + PNG)

---

## 🧬 Algorithms

| Algorithm  | Description |
|------------|-------------|
| **GA**     | Evolutionary algorithm using PMX crossover, mutation, and selection. |
| **ACO**    | Bio-inspired model simulating ant foraging behavior with pheromone trails and heuristics. |
| **Hybrid** | Combines GA's global search with ACO's local refinement of top individuals. |

---

## 📁 Project Structure

```bash
.
├── backend/
│   ├── main.py              # FastAPI backend entry point
│   ├── optimizer.py         # Genetic Algorithm implementation
│   ├── aco_optimizer.py     # Ant Colony Optimization logic
│   ├── hybrid_optimizer.py  # Hybrid GA + ACO implementation
│   ├── cost.py              # OSRM-based travel cost/time calculations
│   ├── evaluate.py          # Fitness calculation with penalties
│   ├── solomon_parser.py    # Solomon VRPTW dataset parser
│   ├── utils.py             # Helper functions and utilities
│   └── analysis_plots.py    # Benchmark runner and visualization scripts
│
├── app.py                   # Streamlit frontend dashboard
├── benchmark_results/       # Output CSVs and plots from benchmarking
├── datasets/                # Sample Solomon dataset files (R101, C101, etc.)
├── img/                     # Figures used in README and documentation
└── README.md                # 📄 This file!

```
1. Clone the Repository
   
```bash
git clone https://github.com/<your-username>/last-mile-delivery-optimizer.git
cd last-mile-delivery-optimizer
```

2.  Install Dependencies
   
```bash
Use venv or conda to manage a clean environment.
```
pip install -r requirements.txt

3. Set Up OSRM (Routing Backend)
```bash
# Download regional OSM map (e.g., Ontario)
wget http://download.geofabrik.de/north-america/canada/ontario-latest.osm.pbf

# Preprocess the data
osrm-extract -p profiles/car.lua ontario-latest.osm.pbf
osrm-contract ontario-latest.osrm

# Start the OSRM routing server
osrm-routed ontario-latest.osrm
```

4.  Run the Application

Start the Backend
```bash
uvicorn backend.main:app --reload --port 8000
```
Start the Frontend
```bash
streamlit run app.py
```
Open http://localhost:8501 in your browser.

5. Evaluation & Benchmarking
```bash
Run benchmark experiments with plotting:
```

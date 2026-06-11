# Least Laxity First (LLF) Scheduler

A Python-based real-time scheduling simulator implementing the **Least Laxity First (LLF)** algorithm with an interactive GUI and Gantt chart visualization.

---

## 📌 Overview

The **Least Laxity First (LLF)** scheduling algorithm is a preemptive real-time scheduling strategy that always selects the task with the **minimum laxity** (slack time) for execution.

> **Laxity** = Absolute Deadline − Current Time − Remaining Execution Time

---

## 🚀 Features

- Interactive GUI built with `tkinter` and `ttkbootstrap`
- Dynamic process input (Arrival Time, Period, Execution Time, Deadline)
- Input validation with helpful error messages
- Utilization check (ensures total CPU utilization ≤ 1.0)
- Scrollable Gantt chart with color-coded processes
- Hyperperiod-based simulation using LCM of all periods

---

## 🛠️ Requirements

- Python 3.x
- [ttkbootstrap](https://ttkbootstrap.readthedocs.io/)

Install dependencies:

```bash
pip install ttkbootstrap
```

---

## ▶️ How to Run

```bash
python LLF_GUI.py
```

---

## 📋 Input Parameters

| Parameter | Description | Constraint |
|-----------|-------------|------------|
| **AT** | Arrival Time | ≥ 0 |
| **PER** | Period | > 0 |
| **EX** | Execution Time | > 0 and ≤ DL |
| **DL** | Deadline | > 0 and ≤ PER |

> ⚠️ Total utilization (Σ EX/PER) must be ≤ 1.0 for a feasible schedule.

---

## 🔢 Sample Input

| Process | AT | PER | EX | DL |
|---------|----|-----|----|----|
| P1      | 0  | 4   | 1  | 4  |
| P2      | 0  | 6   | 2  | 6  |
| P3      | 0  | 12  | 3  | 12 |

---

## 📊 Algorithm Steps

1. **Input** – User enters process parameters via GUI.
2. **Validate** – System checks constraints and schedulability.
3. **Simulate** – Over the hyperperiod (LCM of periods), at each time unit:
   - Release new instances of processes.
   - Compute laxity for all ready processes.
   - Schedule the process with the **minimum laxity**.
4. **Visualize** – Gantt chart rendered on a scrollable canvas.

---

## 📁 Project Structure

```
LLF-PROJECT/
├── LLF_GUI.py       # Main application source code
├── README.md        # Project documentation
└── previous files/  # Archived/older project files
```

---

## 👤 Author

**Hari Muthu Ganesh**  
GitHub: [@HariMuthuGanesh](https://github.com/HariMuthuGanesh)

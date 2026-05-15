# BillScheduler — CPU Scheduling for Personal Finance

A web-based interactive simulator that applies **CPU scheduling algorithms** to personal bill management.

## Live Demo

Open `index.html` in any browser — no server or installation required.

## Overview

BillScheduler models monthly bills as "processes" in a CPU scheduler. Each bill has an arrival time (issue date), burst time (amount), and deadline (due date). The simulator shows how different scheduling strategies affect late fees, wait times, and fairness across a billing cycle.

## Algorithms Implemented

| ID | Name | Description |
|----|------|-------------|
| FCFS | First-Come-First-Served | Pays bills in the order they were issued |
| RR | Round Robin | Distributes funds evenly each cycle (configurable quantum) |
| SPN | Shortest Process Next | Pays smallest balance first (Debt Snowball) |
| SRT | Shortest Remaining Time | Preemptive SPN — switches to smaller arriving bills |
| HRRN | Highest Response Ratio Next | Balances urgency and wait time to prevent starvation |
| MLF | Multilevel Feedback Queue | Three priority queues: Critical → Important → Optional |
| MFRF ★ | Min Financial Regret First | **Custom algorithm** — prioritizes by (daily penalty + interest) / balance |

## Features

- **4 household profiles** — Single Adult, Family of 4, Recent Graduate, Mid-Month Crisis
- **Gantt chart** — visual payment timeline with due-date markers and late-zone highlighting
- **Metrics panel** — total late fees, avg turnaround/wait, Jain's Fairness Index, interest cost
- **Algorithm comparison** — run all 7 algorithms side-by-side with bar charts and a full metrics table
- **Custom bill entry** — add bills with name, amount, category, issue/due day, APR, late fee, and MLF queue

## How to Run

1. Clone or download this repository
2. Open `index.html` in a web browser
3. Select a household profile from the sidebar
4. Choose a scheduling algorithm
5. Click **Run Simulation** or **Compare All Algorithms**

## Project Context

Built as a course project for **Foundations of Cybersecurity / Operating Systems** — demonstrating how classical OS scheduling theory maps to real-world financial decision-making.

## Tech Stack

- Pure HTML / CSS / JavaScript (no frameworks, no build step)
- Google Fonts (Outfit, JetBrains Mono) — loaded via CDN

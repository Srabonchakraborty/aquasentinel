# AquaSentinel

AquaSentinel helps a water utility decide which possible leak to check first, how sure it is, and why. It was built by a team from EWU Innovators for the final of NeuraHack 2026 at North South University.

**[See the full code in the team repository](https://github.com/SameerAlSahab/AquaSentinel)**

![AquaSentinel architecture](docs/architecture.png)

## The problem

A city utility loses water before it can bill for it, and it has few repair crews. The warning signs are messy: night flow creeps up, pressure sensors go quiet, and people send repeated or vague complaints in Bangla, English and Banglish.

## How it works

Four parts look at the same area from different sides. Their findings are combined into one ranked list, and a person makes every final decision.

| Part | What it looks at |
| --- | --- |
| Temporal | Unusual water use and night flow, compared with a 28-day baseline |
| Hydraulic | Pressure events, open work orders and whether the sensors are up to date |
| Citizen reports | Complaints in three languages, matched to an area, with repeats removed |
| Impact | People affected, nearby clinics and schools, water lost and repair deadlines |

When the data is late or the signals disagree, the system lowers its confidence and asks for a human review.

**Methods:** Random Forest, z-scores, CUSUM, TF-IDF text matching, log-odds fusion and the Hungarian algorithm for matching crews to jobs.

**Built with:** Python, FastAPI, scikit-learn, SQLite, Docker, Prometheus and Grafana.

## What is in this repository

This repository holds the design and the data. The application code is in the [team repository](https://github.com/SameerAlSahab/AquaSentinel).

| Path | What it holds |
| --- | --- |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | How each part works and how data moves between them |
| `docs/architecture.png`, `.svg`, `.pdf` | The diagram above |
| `data/synthetic_history_generated.csv` | 224 generated rows: 28 days for 8 areas |
| `data/dma_metrics_full_with_labels.csv` | The generated rows together with the 17 original ones |
| `data/original_samples/` | Sample files supplied by the NeuraHack organisers |
| [`data/DATA_NOTE.md`](data/DATA_NOTE.md) | How the data was made, and its limits |

## Limits

All the data is synthetic, and most of the history is generated. The results show how the system behaves, not how accurate it would be on a real water network.

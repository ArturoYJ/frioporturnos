# FríoPorTurnos

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org)
[![Zero Dependencies](https://img.shields.io/badge/Runtime_Deps-0_External-10b981?style=for-the-badge)](#quick-start-offline--zero-dependencies)
[![CI](https://img.shields.io/github/actions/workflow/status/ArturoYJ/frioporturnos/ci.yml?branch=main&style=for-the-badge&label=CI%20Tests)](https://github.com/ArturoYJ/frioporturnos/actions/workflows/ci.yml)
[![Tests](https://img.shields.io/badge/Tests-213_Passing-a78bfa?style=for-the-badge)](#testing--verification)

**Zero-dependency multi-objective cold-chain container design optimizer and thermal simulator.**

FríoPorTurnos uses evolutionary search (**NSGA-II** Pareto optimization and a classic weighted GA mode) to design dual-compartment refrigerated containers with independent doors and select which delivery orders to load. Every candidate finalist must satisfy delivery time windows, vehicle mass limits, 3D packing geometry, conservative axial unloading order, and thermal bounds up to delivery—implemented across **23 Python standard-library modules** (`dependencies = []`) with a local **Three.js / SVG** visualization server and a deterministic audit/replay CLI.

<p align="center">
  <img src="docs/assets/viewer-3d.png" alt="FríoPorTurnos interactive Three.js WebGL 3D dual-compartment container viewer with live package inspection and timeline slider" width="100%" />
</p>

---

## Authorship & Engineering Contributions

> **Fork attribution:** This repository is a curated fork of [`IsaacEspinoza0406/frioporturnos`](https://github.com/IsaacEspinoza0406/frioporturnos) created to present the project with English technical documentation, CI verification, and visual evidence on my GitHub profile. Upstream commit history and author attribution are preserved intact.

According to GitHub's upstream contributor history, **69 of 81 commits (85.2%)** were authored by **[@ArturoYJ](https://github.com/ArturoYJ)**. Key engineering contributions include:

- **Multi-Objective Evolutionary Search (`NSGA-II`):** Implemented Pareto-front ranking and fixed crowding-distance computation on constant axes and tied objective values (`90004c6`, `a047542`), plus dynamic capacity and bilevel packing (`5a62345`).
- **Geometric Unloading & Thermal Decoupling:** Enforced conservative axial unloading validation and decoupled thermal evaluation from trace reconstruction (`5a73ab3`), ensuring separate accounting for search, trace replay, and verification.
- **Deterministic Audit & Benchmark Recovery:** Recovered the exact 80-order audit benchmark (`e385c62`), wired one-variable-at-a-time preset comparisons (`cbd83cf`), and deduplicated/verified finalist layouts (`fedd92d`, `6270dba`).
- **Isometric SVG & Accessibility:** Built the isometric dual-compartment SVG projection (`fee7a22`), door-opening highlights tied to stop events, and keyboard accessibility in the local web interface (`312a6e0`).
- **Offline Reproducible Delivery:** Packaged the application with zero external Python packages or CDN calls and documented deterministic replay workflows (`2d3639e`).

---

## System Architecture

```mermaid
flowchart LR
    A["Scenario & Climate Profiles<br/>(data/ & presets)"] --> B["Search Space & Bilevel Packing<br/>(search_space.py, models.py)"]
    B --> C["Evolutionary Optimizer<br/>(NSGA-II / Classic GA)"]
    C --> D["Physical & Geometric Evaluator<br/>(thermal.py, unloading.py)"]
    D -->|Valid Finalists| E["Report & Provenance<br/>(report_provenance.py)"]
    E --> F["Deterministic Replay CLI<br/>(verify_search.py --replay)"]
    E --> G["Local Web Viewer<br/>(webapp.py: Three.js + Isometric/2D SVG)"]
```

---

## Visual Showcase

| Isometric SVG Projection (with WebGL Fallback) | Thermal Trajectory & Delivery Margins |
| :---: | :---: |
| <img src="docs/assets/viewer-isometric.png" alt="Dual-compartment isometric SVG projection with highlighted front doors and stacked packages" width="100%" /> | <img src="docs/assets/thermal-curve.png" alt="Package temperature curve from departure to delivery inside allowed thermal bounds" width="100%" /> |
| Dual-compartment layout with highlighted door openings (`PUERTA 1` / `PUERTA 2`), color-coded stops, and automatic fallback when WebGL is unavailable. | Simulated compartment temperature trajectory up to delivery, tracking door-opening exposure, finite refrigerant energy depletion, and minimum thermal margin. |

---

## Quick Start (Offline & Zero Dependencies)

Requires **Python 3.11+** with the system IANA timezone database available (no `pip install` or virtual environment required):

```bash
python3.11 -m frioporturnos.webapp
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser (pass `--port 8001` if port `8000` is busy; press `Ctrl+C` to stop). On Windows, run `py -3.11 -m frioporturnos.webapp`.

1. Open **Ejecutar → Configuraciones para comparar** and load any built-in preset (all presets run offline without `.local-data` or CDNs).
2. Return to **Ejecutar → Optimizar esta ronda** and run either **Clásico** or **NSGA-II** mode.
3. Inspect up to three distinct valid finalists under **Resultados**, switching between **2D SVG plan**, **Isometric SVG**, and **Interactive 3D (Three.js)**.

---

## Deterministic Audit & Replay CLI

Export a JSON report from any custom round and independently verify its finalists or replay the search from the same revision and inputs:

```bash
python3.11 -m frioporturnos.verify_search report.json --replay --export audit.json
```

To reconstruct the full trace of a specific finalist even when the UI sampled points for display, append:

```bash
python3.11 -m frioporturnos.verify_search report.json --trace-jsonl trace.jsonl --run 1 --rank 1
```

---

## Testing & Verification

The repository includes **213 automated tests** (195 Python unit/integration tests and 18 Node.js viewer tests), executed automatically on every push and pull request via [GitHub Actions](.github/workflows/ci.yml):

```bash
# Python core, thermal model, unloading, NSGA-II, and HTTP server (195 tests)
python3.11 -m unittest discover -s tests -v

# Frontend viewer, timeline sampling, WebGL fallback, and door highlights (18 tests)
node --test tests/*.test.cjs
```

---

## Modeling Scope & Technical Documentation

- **Valid vs. Unevaluated:** `Valid` means every constraint passed verification. Incomplete integrations are recorded as `not evaluated`, not `infeasible`.
- **Unloading Simplification:** Each door is modeled as its full interior cross-section; structural clearances, gasket wear, operator maneuvers, and vehicle dynamics are outside the simulation scope.
- **Climate Profiles:** Bundled Mexican state capital profiles cover specific 2025 dates; if a local override exists in `.local-data`, it takes precedence over bundled defaults.

### Technical Docs (Spanish)
- [Search & Fitness Formulation](docs/Busqueda.md)
- [Thermal Model & Refrigerant Depletion](docs/Modelo_Termico.md)
- [Algorithmic Performance Cases](docs/casos-rendimiento-algoritmico.md)
- [Offline Reproducibility & Audit Commands](docs/entrega-offline.md)
- [Climate Profiles & Attribution](docs/clima-capitales-local.md)
- [Requirements & Evidence Matrix](docs/matriz-entrega-local.md)

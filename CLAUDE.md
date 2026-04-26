# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

`resp_metrics` is a Python package that computes cycle-by-cycle ventilatory metrics (BF, VT, VE, Ti, Te, I:E, PIF, PEF, PEEP, Ppeak, etc.) from respiratory signals exported as `.txt` files from ADInstruments LabChart. It relies on [`labchart_parser`](https://github.com/Neures-1158/lachart_txt_parser) (a git dependency) for parsing those files.

## Setup and Commands

```bash
# Development install (editable)
pip install -e ".[dev]"

# With optional plotting support
pip install -e ".[dev,plot]"

# Lint
ruff check src/

# Type check
mypy src/

# Tests (no test suite exists yet — pytest is declared as a dev dependency)
pytest

# Run the example script
python examples/example_usage.py
```

## Architecture

The package follows a three-stage pipeline:

```
LabChartFile (labchart_parser)
    → cycles_from_comments()       # cycles.py
    → ventilatory_from_cycles()    # ventilatory.py   (spontaneous breathing)
    OR mechanical_from_cycles()    # mechanical_vent.py (mechanical ventilation)
```

`api.py::compute_from_labchart` is the single high-level entry point that orchestrates this pipeline. It returns a dict with keys `meta`, `cycles`, `ventilatory`, and `ventilator`.

### Module responsibilities

| Module | Function | Purpose |
|---|---|---|
| `cycles.py` | `cycles_from_comments` | Pairs INSPI → EXPI comment timestamps into a cycles DataFrame |
| `ventilatory.py` | `ventilatory_from_cycles` | Computes Ti, Te, Ttot, BF, VT, VE, PIF, PEF, IE for spontaneous breathing |
| `mechanical_vent.py` | `mechanical_from_cycles` | Same ventilatory metrics **plus** PEEP, Ppeak, Pplat, dP, Cstat, R, MAP for mechanical ventilation |
| `api.py` | `compute_from_labchart` | High-level orchestrator; selects the spontaneous or mechanical path |

## Key Conventions

**Flow sign convention differs between modes:**
- Spontaneous breathing: flow is **negative during inspiration** (L/min). `ventilatory_from_cycles` negates flow to get positive VT.
- Mechanical ventilation: flow is **positive during inspiration** (L/min). `mechanical_from_cycles` integrates flow directly.

Both modules convert flow from L/min → L/s internally before computation.

**Cycles DataFrame column naming:** `cycles_from_comments` outputs `t_inspi` (not `t_insp`). Both `ventilatory_from_cycles` and `mechanical_from_cycles` accept either `t_insp` (preferred) or `t_inspi` (legacy fallback) via a runtime column check.

**VT computation:** If a volume column is provided, VT = ΔVolume over inspiration. Otherwise, VT is estimated by trapezoidal integration of flow.

**Pplat / Cstat / R are NaN by default** unless an inspiratory hold is present in the signal — plateau detection requires a low-flow window (|F| < 0.05 L/s for ≥ 0.1 s near end-inspiration).

**Driving pressure (dP) fallback:** if Pplat is NaN, dP = Ppeak − PEEP instead of Pplat − PEEP.

## Package Layout

```
src/resp_metrics/       # importable package (src layout)
examples/
  data/                 # example LabChart .txt exports
  example_usage.py
pyproject.toml          # build config; dev extras: pytest, ruff, mypy; plot extra: matplotlib
```

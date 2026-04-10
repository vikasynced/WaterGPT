# WaterGPT 💧
### A Natural Language Interface for Live Hydraulic Simulation of Water Distribution Networks

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/)
[![WNTR 1.4.0](https://img.shields.io/badge/WNTR-1.4.0-blue)](https://github.com/USEPA/WNTR)

**Author:** Vikash Kumar | vikasynced@gmail.com  
**Status:** Research prototype — validation paper under review at Environmental Modelling & Software

---

## What is WaterGPT?

WaterGPT lets water engineers analyse EPANET network models by typing plain-English questions — no programming required. It pairs the [WNTR](https://github.com/USEPA/WNTR) hydraulic simulation library with the Claude Sonnet 4.5 LLM to:

- Run live hydraulic simulations from natural language queries
- Identify pressure-deficient nodes and flag critical zones
- Detect high-velocity pipes and assess leak risk
- Calculate ILI and UARL for non-revenue water audits
- Simulate pipe failure scenarios ("What if pipe 10 fails?")
- Generate research-quality technical reports and paper sections

---

## Quick Start

### 1. Open the tool
Just open `WaterGPT.html` in any modern browser (Chrome, Firefox, Edge). No installation needed.

### 2. Get a Claude API key
- Go to [console.anthropic.com](https://console.anthropic.com)
- Create a free account
- Generate an API key (starts with `sk-ant-api03-...`)
- Paste it in the sidebar

### 3. Upload your network
Upload any EPANET `.INP` file, or use the built-in Net1 demo network.

### 4. Ask questions
```
"Which nodes have pressure below minimum requirements?"
"Where are the highest leak risk pipes?"
"What happens if pipe P-10 fails?"
"Calculate the ILI score for this network"
"Write a methodology section for a paper about this analysis"
```

---

## Repository Structure

```
watergpt/
├── WaterGPT.html              ← Main tool (open in browser)
├── README.md                  ← This file
├── LICENSE                    ← MIT License
├── requirements.txt           ← Python dependencies (for simulation scripts)
│
├── simulation/
│   ├── run_net1.py            ← Live WNTR simulation on Net1
│   ├── run_net3.py            ← Live WNTR simulation on Net3
│   ├── benchmark_timing.py    ← Timing benchmark (20 runs)
│   ├── net1_simulation_log.txt   ← Raw output log (Net1)
│   └── net3_simulation_log.txt   ← Raw output log (Net3)
│
├── prompts/
│   └── system_prompt.txt      ← Full Claude system prompt used in the tool
│
├── validation/
│   └── query_response_log.csv ← All 30 query-response pairs with scores
│
└── docs/
    └── WaterGPT_UserManual.docx
```

---

## Validation Summary

Validated on EPANET Net1 (9 junctions) and Net3 (92 junctions).

| Network | Queries | Correct | Accuracy | Bootstrap 95% CI |
|---------|---------|---------|----------|-----------------|
| Net1    | 20      | 18      | 90%      | 75.0–100%       |
| Net3    | 10      | 9       | 90%      | 60.0–100%       |
| **Combined** | **30** | **27** | **90%** | **76.7–100%** |

Simulation timing: Net1 mean 29.5 ms, Net3 mean 1,273 ms (WNTR engine only).

---

## Citing This Work

If you use WaterGPT in your research, please cite:

```bibtex
@article{kumar2026watergpt,
  title={WaterGPT: A Natural Language Interface for Live Hydraulic Simulation 
         of Water Distribution Networks Using Large Language Models},
  author={Kumar, Vikash},
  journal={Environmental Modelling \& Software},
  year={2026},
  note={Under review}
}
```

---

## Reproducibility

All tables in the paper are generated from live WNTR simulations. To reproduce:

```bash
pip install wntr
python simulation/run_net1.py
python simulation/run_net3.py
```

The `.INP` files for Net1 and Net3 are distributed with WNTR and available at https://github.com/USEPA/WNTR

---

## License

MIT License — see [LICENSE](LICENSE). You are free to use, modify, and distribute this tool with attribution.

---

## Contact

Vikash Kumar — vikasynced@gmail.com  
Open to research collaboration, especially from utilities with anonymised real-network datasets.

# 🧠 Active Inference & Free Energy Principle — Knowledge Graph & Ontology Explorer

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://streamlit.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

An interactive web application for exploring the conceptual landscape of **Active Inference** and the **Free Energy Principle**. Built with [Streamlit](https://streamlit.io), [NetworkX](https://networkx.org), and [PyVis](https://pyvis.readthedocs.io).

![Active Inference Knowledge Graph](https://img.shields.io/badge/Status-Production--Ready-brightgreen)

---

## Overview

Active Inference is a unifying framework from computational neuroscience that casts perception, action, and learning as processes of variational inference on a generative model of the world. The **Free Energy Principle** (FEP), introduced by Karl Friston, proposes that all self-organising systems minimize a quantity called *variational free energy* — providing a first-principles account of adaptive behaviour.

This application provides:

- **Interactive Knowledge Graph** — A dynamic, explorable network of core Active Inference concepts, color-coded by category (Theory, Mathematics, Architecture, Objective Functions, Toolkits).
- **Concept Index** — Detailed definitions, mathematical formulations (LaTeX), and links to the open-source ecosystem for each node in the graph.
- **Category Filtering & Search** — Sidebar controls to filter the graph by category or search for specific concepts.

The ontology is designed to be a living resource for researchers, students, and practitioners working at the intersection of neuroscience, machine learning, robotics, and philosophy of mind.

---

## Getting Started

### Prerequisites

- Python 3.9+

### Installation

```bash
git clone https://github.com/<your-username>/active-inference-explorer.git
cd active-inference-explorer
pip install -r requirements.txt
```

### Run Locally

```bash
streamlit run app.py
```

The app will open at `http://localhost:8501`.

### Deploy to Streamlit Community Cloud

1. Push this repository to GitHub.
2. Go to [share.streamlit.io](https://share.streamlit.io) and connect your repo.
3. Set the main file path to `app.py`.
4. Deploy.

---

## Project Structure

```
active-inference-explorer/
├── app.py               # Main Streamlit application
├── requirements.txt     # Python dependencies
└── README.md            # This file
```

---

## Ontology Categories

| Category              | Color   | Examples                                            |
|-----------------------|---------|-----------------------------------------------------|
| **Theory**            | Blue    | Active Inference, Free Energy Principle, Predictive Processing |
| **Mathematics**       | Purple  | Variational Free Energy, KL Divergence, Bayesian Inference     |
| **Architecture**      | Green   | Generative Model, Markov Blanket, Belief Updating              |
| **Objective Functions**| Orange | Expected Free Energy, Epistemic Value, Pragmatic Value         |
| **Toolkits**          | Pink    | pymdp, RxInfer.jl, SPM, Active Inference Institute            |

---

## Community & Ecosystem

- **[Active Inference Institute](https://www.activeinference.org/)** — Community hub for education, research, and open-source development.
- **[pymdp](https://github.com/infer-actively/pymdp)** — Python library for simulating Active Inference agents using partially observable Markov decision processes (POMDPs).
- **[RxInfer.jl](https://rxinfer.ml/)** — Julia package for scalable Bayesian inference via reactive message passing.
- **[SPM (Statistical Parametric Mapping)](https://www.fil.ion.ucl.ac.uk/spm/)** — MATLAB suite for neuroimaging analysis grounded in the Free Energy Principle.

---

## Contributing

Contributions are welcome! If you'd like to add concepts, refine definitions, or improve the graph layout, please open an issue or submit a pull request.

---

## License

This project is released under the [MIT License](https://opensource.org/licenses/MIT).

---

## References

- Friston, K. (2010). *The free-energy principle: a unified brain theory?* Nature Reviews Neuroscience, 11(2), 127–138.
- Parr, T., Pezzulo, G., & Friston, K. J. (2022). *Active Inference: The Free Energy Principle in Mind, Brain, and Behavior.* MIT Press.
- Da Costa, L., et al. (2020). *Active Inference on Discrete State-Spaces: A Synthesis.* Journal of Mathematical Psychology, 99, 102447.
- Heins, C., et al. (2022). *pymdp: A Python library for active inference in discrete state spaces.* Journal of Open Source Software, 7(73), 4098.

Dev Container: Python + Jupyter
================================

This repository contains a simple VS Code Dev Container for Python development with first-class Jupyter Notebook support. It also includes Node.js (v18) to support agent tooling if needed.

Getting Started
---------------

- Open the folder in VS Code and select: "Reopen in Container".
- Wait for the container to build and post-create steps to finish.
- Open or create a `.ipynb` notebook. Select the kernel named: `Python (container)`.

What’s Included
--------------

- Python 3.11 (from `mcr.microsoft.com/devcontainers/python:3.11`)
- Node.js 18 (Dev Containers feature)
- VS Code extensions preinstalled:
  - `ms-python.python`, `ms-python.vscode-pylance`
  - `ms-toolsai.jupyter`, `ms-toolsai.jupyter-keymap`, `ms-toolsai.jupyter-renderers`
- Jupyter + IPykernel installed and registered during `postCreateCommand`
- Common data-science libs via `requirements.txt`: numpy, pandas, matplotlib, seaborn, scikit-learn, scipy
- Sample notebook at `notebooks/intro.ipynb`

Notes
-----

- Port `8888` is forwarded for local Jupyter servers if you decide to run `jupyter lab` in the container.
- If you want a specific "Codex" agent or extension preinstalled, let me know which one and I can add it to the container setup.
  - Node 18 is already available, so adding an npm-based agent/CLI is easy.

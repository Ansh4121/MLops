# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **notebook-only** MLOps course lab. There is no web API, database, Docker stack, or `requirements.txt`. End-to-end development means running `kmeans.ipynb` locally or in Jupyter Lab.

### Services

| Service | Purpose | How to start |
|--------|---------|--------------|
| **Jupyter Lab** | Interactive dev for `kmeans.ipynb` | See `package.json` N/A — use command below |

No other long-lived services are required.

### Commands (from repo root `/workspace`)

Ensure user-local Python tools are on `PATH` (after `pip install --user`, binaries live in `~/.local/bin`):

```bash
export PATH="$HOME/.local/bin:$PATH"
```

**Install / refresh dependencies** (also used as the VM update script):

```bash
pip3 install --user numpy matplotlib scikit-learn jupyter nbconvert ipykernel
```

**Run Jupyter Lab (dev mode):**

```bash
jupyter lab --no-browser --ip=127.0.0.1 --port=8888
```

For headless Cloud VMs, set `MPLBACKEND=Agg` when executing plots outside the notebook UI.

**Execute the notebook non-interactively:**

```bash
MPLBACKEND=Agg jupyter nbconvert --to notebook --execute kmeans.ipynb --output /tmp/kmeans.executed.ipynb
```

**Lint / test:** Not configured in-repo. Validation is running the notebook or the core Python imports above.

### Gotchas

- **scikit-learn API change:** The last notebook cell uses `KMeans(..., algorithm='full')`. In scikit-learn 1.x, use `algorithm='lloyd'` instead of `'full'`. Until the notebook is updated, `nbconvert --execute` fails on that cell; earlier cells and interactive Jupyter runs for the main lab still work.
- **Headless plotting:** Use `MPLBACKEND=Agg` for CLI/nbconvert runs so `plt.show()` does not require a display.
- **Colab:** The notebook badge targets Google Colab; local dev uses Jupyter as above.

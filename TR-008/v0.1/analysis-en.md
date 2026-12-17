# Offline analysis

Python 3 standard library only: run `python analyze.py` in the bundle directory. The script checks effective throughput against generated tokens divided by wall time, recomputes median, min, max and sample SD for valid non-warmup observations, and checks the published analysis.json. For cache pairs it verifies the numerical reduction formula. This is offline reanalysis, not a model rerun. Original runners, model weights and internal environment records remain private.

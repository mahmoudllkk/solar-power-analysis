# Space Weather & Satellite Solar Array Telemetry Analytics

**Student:** Mahmoud Mostafa Abdel-Halim Mohamed, ID 931260136

## What is in this folder

| Item | What it is |
|---|---|
| `Final_Presentation.pptx` / `.pdf` | Final presentation: problem, methodology, visual results, decision log, conclusions (same slides in two formats; speaker notes are in the PPTX) |
| `Solar_Power_Analysis.ipynb` | Complete executable notebook, Parts 1–8, already run with all outputs |
| `data/` | The two original files, unchanged |
| `figures/` | Every figure, written by the notebook |
| `results/` | Every table (metrics, tests, decision log), written by the notebook |
| `requirements.txt` | Python packages |

## How to run

Tested with Python 3.11 and 3.15. Open a terminal in this folder:

```bash
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace Solar_Power_Analysis.ipynb
```

Or open the notebook in Jupyter / VS Code and choose *Run All*. A full run takes under a minute. The random
seed is fixed, so the accuracy numbers come out the same every time (only the measured run times change).

## The answer in short

* A Fourier ridge on the 90-minute orbit phase forecasts the next 5-minute mean power with **0.092 W MAE**
  (about 2 % of the sunlit output), 84 % better than persistence. In steady sunlight it reaches the noise floor;
  in eclipse it is exact.
* Extra trees and gradient boosting reach the same accuracy. The differences are statistically detectable
  (0.016 mW) but far too small to matter (equivalent within ±1 %), so the smallest, most interpretable model
  is chosen.
* Bonus: **no statistically or practically meaningful relationship** between space weather (including the
  10–11 May storm) and the power, voltage or current of either panel, at any delay up to 24 hours. The test
  could have detected a 0.5–0.7 % change.

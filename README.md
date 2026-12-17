# S1 solver: one focused, Nyquist-sampled, sufficiently dosed SEM image

A solution to the `sem_resolution_dose` challenge (tasks S1-a, S1-b, S1-c) of the
[ML in Microscopy Hackathon 3](https://github.com/christophys/MLM3_Challenges): given a target resolution and a high
tension, acquire one image of the gold-on-carbon specimen on the GeminiSEM 500 twin that has that resolution, is
sampled at Nyquist and has a gold/carbon contrast-to-noise ratio of at least 5, in as little instrument time as possible.

The solver focuses, corrects astigmatism, aligns the aperture and centres the stigmators from image pairs alone. It
uses only SmartSEM `Get` / `Set` / `Execute` / `Grab` calls and never reads the twin's hidden state.

**Read the report first:** [solver/S1_REPORT.pdf](solver/S1_REPORT.pdf) (two pages) has the results, the method with a worked
power-spectrum example, the limitations and what it would take to run on a real microscope.

## Result

All 69 verification runs passed on practice seeds (15 distinct seeds).

| Backend | Runs | Passed | Mean score | Instrument time |
|:---|---:|---:|---:|:---|
| SEM twin (option A) | 30 | 30 | 0.974 | 1.1-3.0 s |
| Challenge harness (option B) | 39 | 39 | 0.962 | 2.0-2.9 s |

The secret seeds are untested.

## Contents

| Path | What it is |
|:---|:---|
| `solver/s1_solver.py` | The solver: `solve(session, task=None)` and a command line |
| `solver/blurfit.py` | Image-only estimators: blur difference of a focus pair, image shift, contrast-to-noise |
| `solver/S1_REPORT.pdf`, `solver/S1_REPORT.md` | The report and its source |
| `solver/README.md` | Development notes: calibration constants, guards, per-seed results, known limits |
| `solver/report/` | Scripts that produce the report's figures, and the figures |

## Setup

The solver needs the challenge code and EDMORE, which are not part of this repository. Clone the challenges next to
the `solver/` folder (the solver looks for `MLM3_Challenges/` there) and follow their instructions for EDMORE:

```sh
git clone https://github.com/jwestraadt/mlm3-sem-s1-solver && cd mlm3-sem-s1-solver
git clone https://github.com/christophys/MLM3_Challenges
pip install -r MLM3_Challenges/requirements.txt
```

See the [challenge README](https://github.com/christophys/MLM3_Challenges/blob/main/sem_resolution_dose/README.md)
for how to start the SEM twin.

## Run

On the SEM twin (it must be running on port 8300):

```sh
python -X utf8 solver/s1_solver.py --task S1-a --seed 3
```

On the in-process challenge harness (no server needed):

```sh
python -X utf8 solver/s1_solver.py --task S1-a --seed 3 --backend harness
```

The output is one line of JSON: the challenge's own score for the run plus the final settings. Add `--verbose` for
the per-stage estimates. The final frame is saved to `runs/`.

## What is not here

The development notes and the report mention `diag_*.py` scripts and log files under `runs/`. Those are
development-only (most of the diagnostic scripts read the twin's hidden state to check the solver against the truth)
and are not included in this repository.

To rebuild the PDF from `solver/`:

```sh
pandoc S1_REPORT.md -o S1_REPORT.pdf --columns=400 --pdf-engine=xelatex -V mainfont="Cambria" -V monofont="Consolas" -V mathfont="Cambria Math"
```

## Licence

Apache License 2.0; see [LICENSE](LICENSE) and [NOTICE](NOTICE).

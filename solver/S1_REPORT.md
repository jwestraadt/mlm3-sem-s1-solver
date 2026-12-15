---
title: "S1 solution report: one focused, Nyquist-sampled, sufficiently dosed SEM image"
subtitle: "ML in Microscopy Hackathon 3, challenge `sem_resolution_dose` (GeminiSEM 500, gold on carbon), tasks S1-a, S1-b, S1-c"
geometry: margin=2.1cm
fontsize: 10pt
colorlinks: true
header-includes:
  - \usepackage{booktabs}
  - \usepackage{float}
  - \usepackage{needspace}
  - \floatplacement{figure}{H}
  - \setlength{\parskip}{4pt}
---

Code: `solver/s1_solver.py` and `solver/blurfit.py`. Full development notes: `solver/README.md`.

# 1. Result

The solver passed all 51 verification runs, on both the SEM twin (option A) and the challenge harness (option B).
The same code runs on both; it never checks which backend it is on.

| Backend | Runs | Passed | Mean score | Instrument time |
|:---|---:|---:|---:|:---|
| SEM twin (5 clean seeds + 2 dirty starts, 3 tasks) | 21 | 21 | 0.975 | 1.1-2.5 s |
| Harness (10 seeds, 3 tasks) | 30 | 30 | 0.962 | 2.0-2.9 s |

| Task | Target | Backend | Probe d50 (nm) | Pixel (nm) | CNR (need 5) | Time (s) | Score |
|:---|:---|:---|:---|:---|:---|:---|:---|
| S1-a, 15 kV | 2 nm | twin | 0.79-0.86 | 0.9 | 7.8-9.7 | 1.12-1.39 | 0.977-0.982 |
| | | harness | 0.63-0.64 | 0.9 | 8.5-10.0 | 2.24-2.76 | 0.956-0.964 |
| S1-b, 5 kV | 4 nm | twin | 0.98-1.15 | 1.8 | 10.8-11.9 | 1.13-1.39 | 0.977-0.982 |
| | | harness | 0.88-1.25 | 1.8 | 8.2-8.6 | 2.05-2.57 | 0.959-0.967 |
| S1-c, 15 kV | 10 nm | twin | 0.80-1.21 | 4.5 | 11.0-11.1 | 2.11-2.49 | 0.960-0.966 |
| | | harness | 0.63-0.91 | 4.5 | 9.0-9.1 | 2.33-2.85 | 0.955-0.963 |

The score is $1/(1 + t/60\,\mathrm{s})$, so each run costs 2-4.5 % of the maximum.
Each run was a fresh process, one at a time. The "dirty" starts randomise the stigmators, both alignments, the detector, store, magnification and scan rate before the solver starts.
Raw results: `runs/verify_twin.jsonl`, `runs/verify_twin_dirty.jsonl`, `runs/verify_harness.jsonl`.

# 2. Before and after

Figures 1 to 6 show the same field at the final frame's settings, first in the column state the session starts in and then after the solver has run. Figures 1 to 3 are from the harness and figures 4 to 6 from the SEM twin, all with seed 3. The probe diameter and CNR in the titles are the scorer's values for that frame.

![S1-a (15 kV, target 2 nm), harness seed 3, central 384 x 384 pixels at 0.9 nm per pixel. Left: starting state, fails resolution and dose. Right: the solver's final frame, passes.](report/figs/S1-a_seed3_before_after.png){width=88%}

![S1-b (5 kV, target 4 nm), harness seed 3, central 384 x 384 pixels at 1.8 nm per pixel.](report/figs/S1-b_seed3_before_after.png){width=88%}

![S1-c (15 kV, target 10 nm), harness seed 3, central 512 x 512 pixels of the 2048 x 1536 frame at 4.5 nm per pixel.](report/figs/S1-c_seed3_before_after.png){width=88%}

On the harness the starting probe is about 4 µm out of focus and astigmatic, so gold and carbon are mixed within the probe and the contrast-to-noise ratio is below the limit as well.
For S1-a the solver moved the working distance by +4.0 µm and set the stigmators to (-0.61, +0.77) %, using five image pairs. S1-c starts from the same column state and reaches the same correction with four pairs.

![S1-a (15 kV, target 2 nm), SEM twin seed 3, central 384 x 384 pixels at 0.9 nm per pixel. Left: starting state, with the streaks of an astigmatic probe; fails resolution. Right: the solver's final frame, passes.](report/figs/S1-a_seed3_twin_before_after.png){width=88%}

![S1-b (5 kV, target 4 nm), SEM twin seed 3, central 384 x 384 pixels at 1.8 nm per pixel. Stigmators and both alignments were set to 0 before the run.](report/figs/S1-b_seed3_twin_before_after.png){width=88%}

![S1-c (15 kV, target 10 nm), SEM twin seed 3, central 512 x 512 pixels at 4.5 nm per pixel, same zeroed start. Here the starting state already meets the 10 nm target (probe 5.1 nm, CNR 6.9); the solver still improves both.](report/figs/S1-c_seed3_twin_before_after.png){width=88%}

\needspace{9\baselineskip}
The twin starts closer to focus (within 1 µm) but with strong astigmatism and with the two misalignments the harness does not have. The corrections the solver applied, all found from the images:

| Twin run, seed 3 | Working distance | Stigmators X, Y (%) | Aperture alignment X, Y (%) | Stigmator centring X, Y (%) |
|:---|:---|:---|:---|:---|
| S1-a | +0.88 µm | +1.82, +0.40 | +8.1, -8.3 | -3.8, +13.0 |
| S1-b | +0.87 µm | +3.27, -1.86 | +8.0, -8.4 | -3.8, +13.1 |
| S1-c | +0.87 µm | +1.84, +0.41 | +8.2, -8.2 | -3.8, +13.0 |

The three runs find the same aperture and centring corrections to within 0.2 %, as they should for the same seed, and the two 15 kV runs find the same stigmator setting. S1-a and S1-b used four focus pairs and one centring pair; S1-c, which has no 1 nm stage, used three and one.

# 3. Method in brief

The solver uses only SmartSEM `Get` / `Set` / `Execute` / `Grab` calls and the images. It does not read hidden state and does not use the twin's auto functions.

1. **Defined state.** It reads every control back and sets only what differs, because each `Set` costs instrument time: InLens detector, 20 µm aperture, high-current mode, scan rotation off, 512 x 384 store, scan rate 1. A control with no read-back, or whose `Set` is refused, is treated as absent and the correction that needs it is skipped. This is how the harness, which has no alignment controls, is handled.
2. **Focus pairs, coarse to fine.** Two frames at working distance $+d$ and $-d$ give the defocus, the astigmatism vector and the aperture misalignment (section 4). Stages are (10 nm pixels, $d$ = 5 µm), (3 nm, 1.5 µm), (1 nm, 0.3 µm). S1-b uses 1.5 times coarser pixels and S1-c stops after the second stage. The finest stage repeats, at most three more times, until the residuals are below the task's thresholds.
3. **Gain calibration inside the run**, from two pairs of the first stage (section 4.3).
4. **Stigmator centring**, one pair after the second stage (section 4.5).
5. **Final frame.** The task's store, pixel = 0.45 x target, and the scan rate chosen from an image estimate of the dose (section 4.6).

# 4. The mathematics

## 4.1 Probe blur as a function of defocus and astigmatism

Take a ray that leaves the aperture at angle $\mathbf{a} = (a_x, a_y)$. With defocus $f$ (set working distance minus the true one) and astigmatism vector $\mathbf{A} = (p, q)$, it arrives at the specimen displaced by

$$\mathbf{r} = (f\,\mathbf{I} + \mathbf{M}_A)\,\mathbf{a}, \qquad \mathbf{M}_A = \begin{pmatrix} p & q \\ q & -p \end{pmatrix}.$$

For a uniformly filled aperture of semi-angle $\alpha$ the angles have covariance $(\alpha/2)^2\,\mathbf{I}$. Because $\mathbf{M}_A^2 = |\mathbf{A}|^2\,\mathbf{I}$, the covariance of the probe is

$$\boldsymbol{\Sigma}(f) = s_0^2\,\mathbf{I} + \left(\tfrac{\alpha}{2}\right)^2\left[(f^2 + |\mathbf{A}|^2)\,\mathbf{I} + 2 f\,\mathbf{M}_A\right],$$

where $s_0$ is the in-focus probe size. The solver approximates the probe by a Gaussian with this covariance. That is exact on the twin and approximate on the harness, whose probe is wave-optical.

## 4.2 One image pair gives defocus and astigmatism

An image is the specimen $O$ convolved with the probe, plus noise. Its power spectrum at spatial frequency $\mathbf{k}$ is

$$P(\mathbf{k}) = |\hat O(\mathbf{k})|^2\, \exp\!\left(-4\pi^2\, \mathbf{k}^{\mathsf T}\boldsymbol{\Sigma}\,\mathbf{k}\right) + N,$$

with $N$ the flat noise level. The solver takes two frames of the same field at $f + d$ and $f - d$, estimates $N$ from the highest frequencies and subtracts it. In the ratio of the two spectra the unknown specimen $|\hat O|^2$ cancels:

$$y(\mathbf{k}) = \ln\frac{P_+ - N_+}{P_- - N_-} = c_0 - 4\pi^2\, \mathbf{k}^{\mathsf T}(\boldsymbol{\Sigma}_+ - \boldsymbol{\Sigma}_-)\,\mathbf{k}.$$

The difference of the covariances is linear in the unknowns, because $s_0^2$ and $|\mathbf{A}|^2$ cancel and $(f+d)^2 - (f-d)^2 = 4fd$:

$$\boldsymbol{\Sigma}_+ - \boldsymbol{\Sigma}_- = \left(\tfrac{\alpha}{2}\right)^2 4d\,\left[f\,\mathbf{I} + \mathbf{M}_A\right].$$

With frequencies in cycles per pixel and $\kappa = (\alpha/2)^2\,4d/\mathrm{px}^2$, the model is linear in four parameters:

$$y(\mathbf{k}) = c_0 - 4\pi^2\left[\,D\,(k_x^2 + k_y^2) + P\,(k_x^2 - k_y^2) + Q\,(2 k_x k_y)\right], \qquad f = \frac{D}{\kappa},\quad \mathbf{A} = \frac{(P, Q)}{\kappa}.$$

The isotropic term gives the defocus with its sign, and the two anisotropic terms give the magnitude and direction of the astigmatism. The solver fits this by weighted least squares over the frequencies where both spectra are at least three times the noise level ($0.008 < |\mathbf{k}| < 0.42$). The weight of each frequency is the inverse variance of the log of a noisy power, proportional to $(S/P)^2$ with $S = P - N$. The reduced $\chi^2$ of the fit says whether the pair follows the Gaussian model. Figure 7 shows the data and the fit for the first pair of the S1-a harness run.

![First focus pair of the S1-a harness run (10 nm pixels, d = 5 µm) and the log ratio of its power spectra, measured and fitted. The ratio grows as the square of the frequency (defocus), slightly faster along one direction (astigmatism). The fit gives D = -14.7 pixel², that is a raw defocus of -7.2 µm.](report/figs/S1-a_seed3_fit.png){width=100%}

## 4.3 Gain calibration and the control loop

The true probe differs from the nominal Gaussian in its convergence angle and its shape, so the estimate is the true defocus times an unknown gain:

$$f_{\mathrm{raw}} = g\,f, \qquad g = \kappa_{\mathrm{true}}/\kappa_{\mathrm{nominal}}.$$

The solver measures $g$ from two consecutive pairs of the same stage, between which it has moved the working distance by its own known step $s$:

$$g = \frac{f_{\mathrm{raw},1} - f_{\mathrm{raw},2}}{s}.$$

Both pairs must lie in the linear range ($|f_{\mathrm{raw}}| \le 0.6\,d$) with $\chi^2 \le 0.45$, and $g$ is accepted only between 0.5 and 2.5. The corrections are then

$$\mathrm{WD} \leftarrow \mathrm{WD} - 0.85\,\frac{f_{\mathrm{raw}}}{g}, \qquad \mathbf{stig} \leftarrow \mathbf{stig} - \mathbf{J}_{\mathrm{stig}}^{-1}\,\frac{0.8\,\mathbf{A}_{\mathrm{raw}}}{g},$$

where $\mathbf{J}_{\mathrm{stig}}$ (µm of astigmatism per % of stigmator) is a 2 x 2 matrix measured once. If the gain used is $g$ and the true one is $g_t$, the defocus error after a step is $(1 - 0.85\,g_t/g)$ times the error before. The loop converges without changing sign when $g \ge 0.85\,g_t$, which is why a measured gain below 0.8 is used as 0.8. Before $g$ is known the step is $0.6\,f_{\mathrm{raw}}$, which is stable for any $g$ between 0.85 and 2.5.

\needspace{10\baselineskip}
The S1-a run of figure 1 shows the loop at work:

| Pair | Stage | Raw defocus (µm) | Gain used | Astigmatism (µm) | Action |
|---:|:---|---:|---:|---:|:---|
| 1 | 10 nm, d = 5 µm | -7.18 | 1 (nominal) | 0.33 | out of linear range: damped step |
| 2 | 10 nm, d = 5 µm | +0.13 | 1 (nominal) | 0.58 | step of 1.5 µm for the calibration |
| 3 | 10 nm, d = 5 µm | -1.79 | 1.27 (measured) | 0.20 | g = (0.13 + 1.79) / 1.5 = 1.27 |
| 4 | 3 nm, d = 1.5 µm | -0.03 | 1.27 | 0.05 | |
| 5 | 1 nm, d = 0.3 µm | +0.005 | 1.27 | 0.02 | converged, final frame |

## 4.4 Aperture alignment from the same pair

A misaligned aperture tilts the beam, so the image moves sideways when the focus changes. Between the two frames of a pair the working distance changes by $2d$, and the shift is

$$\boldsymbol{\Delta} = 2d\,\mathbf{J}_{\mathrm{ap}}\,\mathbf{m} \quad\Rightarrow\quad \mathbf{m} = \mathbf{J}_{\mathrm{ap}}^{-1}\,\frac{\boldsymbol{\Delta}}{2d},$$

with $\mathbf{m}$ the misalignment in % and $\mathbf{J}_{\mathrm{ap}}$ a calibrated 2 x 2 matrix. The shift comes from the phase correlation of the pair: the inverse transform of $\hat I_+ \hat I_-^{*} / |\hat I_+ \hat I_-^{*}|$ (low-pass filtered) has its peak at $\boldsymbol{\Delta}$, located to a fraction of a pixel with a parabola. The two frames have different blurs, but a symmetric blur has a real transfer function and adds no phase, so it does not move the peak.

## 4.5 Stigmator centring

If the beam does not pass through the centre of the stigmator, changing the stigmator also deflects the beam. Two frames at fixed focus with the stigmators at $+\delta$ and $-\delta$ (3 %) are shifted by

$$\boldsymbol{\Delta} = 2\delta\,\mathbf{G}_{\mathrm{sa}}\,\mathbf{c} \quad\Rightarrow\quad \mathbf{c} = \mathbf{G}_{\mathrm{sa}}^{-1}\,\frac{\boldsymbol{\Delta}}{2\delta},$$

and `AP_STIG_ALIGN` is reduced by the centring error $\mathbf{c}$. Without this step the stigmator correction itself displaces the final frame on the twin by up to about 200 nm against the scorer's material map, and the scored contrast-to-noise falls to about 0.

## 4.6 Sampling and dose

**Sampling.** The pixel must lie between target / 3 and target / 2. The solver uses 0.45 x target and sets the magnification to $1003.4\,\mathrm{mm} / (W \cdot \mathrm{px})$ for a store $W$ pixels wide.

**Dose.** The scorer computes $\mathrm{CNR} = (\mu_{\mathrm{Au}} - \mu_{\mathrm{C}})/\sqrt{\mu_{\mathrm{C}}}$ in detected electrons per pixel, the gold-carbon contrast over the shot noise of carbon. The solver estimates the same quantity from the last focus pair, $I_a$ and $I_b$:

- contrast $C$: mean of the bright class minus mean of the dark class of the averaged frame (Otsu threshold);
- noise $\sigma$: the specimen cancels in $I_a - I_b$, which has twice the noise variance of one frame. After a high-pass filter $h$ that removes what is left of the blur difference, $\sigma^2 = \langle h(I_a - I_b)^2\rangle / (2 v_h)$ over the dark class, with $v_h$ the filter's response to unit white noise.

Shot noise falls as the square root of the dwell time $\tau$, so the prediction for a candidate scan rate is

$$\mathrm{CNR}_{\mathrm{fast}} = \frac{C}{\sigma}\,\sqrt{\frac{\tau_{\mathrm{fast}}}{\tau_{\mathrm{focus}}}}.$$

Each task has a safe scan rate that gave CNR above 8 in every run. One rate faster is used only when this prediction is at least 7. The estimate reads low (the pair is defocused by $\pm d$ and saturated gold reads low), so the true value is then about 7.8 or more. In the verification this selected the faster rate for S1-a on the twin, saving 0.19 s, and the safe rate everywhere else.

# 5. Worked examples: from an image pair to the corrections

## 5.1 The focus pair: focus, stigmation and aperture

This section follows one focus pair through every step, on the SEM twin (S1-a, seed 3) starting from stigmators and alignments at 0. The pair is the solver's first stage: 10 nm pixels, $d$ = 5 µm, 512 x 384 pixels. Figure 8 shows the intermediate results.

![One focus pair on the misaligned twin, step by step. 1a, 1b: the two frames (central 160 x 160 pixels), blurred along different directions and displaced against each other. 2a, 2b: their power spectra. 3: the log ratio of the two spectra, where the specimen has cancelled. 4: the fitted model. 5: what the fit leaves over. 6: the phase correlation of the two frames, whose peak is the displacement.](report/figs/walk_S1-a_seed3_1.png){width=100%}

**Steps 1 and 2: two frames and their spectra.** The frames are taken at working distance $+d$ and $-d$. Each is multiplied by a Hann window and Fourier transformed, and the squared magnitude is averaged in 4 x 4 blocks. Astigmatism makes each spectrum elliptical, with the long axis turned by 90° between the two frames.

**Steps 3 to 5: log ratio and fit.** The noise floor is subtracted and the log of the ratio is taken wherever both spectra are at least three times the noise (285 frequencies here, half the plane). The weighted least-squares fit of section 4.2 gives, in pixel²,

$$D = -1.43, \qquad P = +1.41, \qquad Q = -1.16, \qquad \chi^2 = 0.17.$$

The saddle shape in panel 3 is the signature of astigmatism: $P$ and $Q$ are as large as $D$. The residual in panel 5 has no structure, so the model describes the pair.

**Focus.** With $\alpha$ = 6.36 mrad, $\kappa = (\alpha/2)^2\,4d/\mathrm{px}^2 = 2.022$ pixel² per µm, so

$$f_{\mathrm{raw}} = \frac{D}{\kappa} = -0.71\ \text{µm} \quad\Rightarrow\quad \Delta\mathrm{WD} = -f_{\mathrm{raw}} = +0.71\ \text{µm}.$$

**Stigmation.** The astigmatism vector and the stigmator change that cancels it are

$$\mathbf{A} = \frac{(P, Q)}{\kappa} = (+0.70,\ -0.57)\ \text{µm}, \qquad \Delta\mathbf{stig} = -\mathbf{J}_{\mathrm{stig}}^{-1}\mathbf{A} = -\begin{pmatrix} -1.188 & 1.853 \\ -1.903 & -1.304 \end{pmatrix} \mathbf{A} = (+1.89,\ +0.58)\ \%.$$

\needspace{6\baselineskip}
**Step 6: aperture.** The phase-correlation peak lies at (+6.26, -1.05) pixels, that is (+63, -11) nm for a focus change of $2d$ = 10 µm. Then

$$\frac{\boldsymbol{\Delta}}{2d} = (+6.26,\ -1.05)\ \text{nm/µm}, \qquad \mathbf{m} = \mathbf{J}_{\mathrm{ap}}^{-1}\frac{\boldsymbol{\Delta}}{2d} = (-8.10,\ +8.27)\ \%, \qquad \Delta\mathbf{ap} = -\mathbf{m} = (+8.10,\ -8.27)\ \%.$$

**Check.** For this example the three corrections were applied in full and the same pair was taken again (figure 9).

| Quantity | First pair | After the correction |
|:---|---:|---:|
| Raw defocus (µm) | -0.71 | -0.03 |
| Astigmatism, magnitude (µm) | 0.90 | 0.06 |
| Shift between the frames (pixels) | 6.35 | 0.03 |
| Aperture misalignment, magnitude (%) | 11.6 | 0.06 |

![The same pair after the corrections of this section, same colour scales. The spectra are round, the log ratio is nearly flat and the correlation peak is at the origin.](report/figs/walk_S1-a_seed3_2.png){width=100%}

One pair removes almost all of the defocus, the astigmatism and the aperture error. The defocus left over is not the same each time: in three repeats of this example it was between -0.03 and -0.15 µm, because the frames are noisy and the gain of section 4.3 is not exactly 1 here. This is why the solver does not apply the first pair in full. It moves the focus by a known step to calibrate the gain, applies half of the astigmatism correction until the gain is known, and then repeats the same calculation at 3 nm and 1 nm pixels.

## 5.2 The stigmator-centring pair

The centring pair comes after focus, stigmation and aperture are roughly right; here that was done with one focus pair at 10 nm and one at 3 nm pixels, as in section 5.1. The pair is taken at fixed working distance and 3 nm pixels, with both stigmators at their current value plus 3 % and minus 3 %. No power spectra are needed: only the displacement of the two frames, from the same phase correlation as in step 6 above (figure 10).

![The stigmator-centring pair on the twin (S1-a, seed 3), central 220 x 220 pixels at 3 nm per pixel. The orange lines mark the same pixel in every frame. Top: before centring, the specimen moves by 122 nm between the two stigmator settings. Bottom: the same pair after the correction, with no displacement. The slight change of blur direction between the two frames is the astigmatism the stigmator step itself adds.](report/figs/centring_S1-a_seed3.png){width=92%}

**Displacement.** The correlation peak lies at (+11.3, +39.1) pixels, that is (+34, +117) nm for a stigmator change of $2\delta$ = 6 %.

**Centring error.** Dividing by $2\delta$ and by the calibrated response $\mathbf{G}_{\mathrm{sa}}$ (nm of image shift per % of stigmator, per % of centring error):

$$\frac{\boldsymbol{\Delta}}{2\delta} = (+5.67,\ +19.53)\ \text{nm/\%}, \qquad \mathbf{c} = \mathbf{G}_{\mathrm{sa}}^{-1}\frac{\boldsymbol{\Delta}}{2\delta} = \begin{pmatrix} 1.500 & 0 \\ 0 & -1.496 \end{pmatrix}^{-1} \begin{pmatrix} 5.67 \\ 19.53 \end{pmatrix} = (+3.78,\ -13.06)\ \%.$$

**Correction.** `AP_STIG_ALIGN` is changed by $-\mathbf{c}$, from (0, 0) to (-3.78, +13.06) %. The matrix is diagonal: stigmator X moves the image along x and stigmator Y along y, with the opposite sign because image y runs downwards.

**Check.** The same pair taken again is displaced by (+0.05, -0.08) pixels, which corresponds to a remaining centring error of 0.03 %.

The correction matters for the final frame, not for the sharpness: with a centring error of this size, every later stigmator change moves the field, and the final frame no longer lies where the scorer's material map expects it (section 4.5).

# 6. What made the difference

- **The in-run gain calibration** made the solver work on the harness. With a fixed convergence angle the estimates there were 1.5-2 times too large and the stigmator correction flipped sign each round: S1-a seed 1 failed (8.3 nm, CNR 4.6) and all runs took about 5 s.
- **Stigmator centring** removed the dose failures on the twin.
- **Skipping redundant `Set` calls** halved the harness time (about 5 s to 2.0-2.9 s); the aperture alone costs 1 s per `Set`.
- **A slower safe scan rate** raised the minimum CNR on the harness from about 6 to 8.2, for 0.1-0.35 s.

# 7. Limits

- **Calibrated on the twin.** The matrices $\mathbf{J}_{\mathrm{stig}}$, $\mathbf{J}_{\mathrm{ap}}$, $\mathbf{G}_{\mathrm{sa}}$ and the starting convergence angles (6.36 mrad at 15 kV, 9.08 mrad at 5 kV) were measured once on the twin. The calibration scripts used hidden state to put the column at focus first; the solve path uses none. The starting convergence angle came from the twin's column read-out, and an image-only measurement agrees within 3-6 %. A different column or high tension needs these re-measured.
- **The harness response is not linear.** Its wave-optical probe gives a gain that depends on defocus, so the measured value scatters (1.05-1.80 at 15 kV). A low value causes one or two small sign flips (0.03-0.2 µm) before convergence. All 30 harness runs still converged.
- **The safe scan rate is fixed per task.** On a much dimmer field or a noisier detector the CNR margin (minimum 7.8 seen) could be smaller.
- **Seeds tested:** 12 distinct seeds. The secret seeds are untested.
- **Twin time is wall-clock** and includes the client's computation, so it varies by about 0.1 s with machine load. For S1-c, about 0.7 s is counted after the final grab, mostly the scorer fetching the truth maps.

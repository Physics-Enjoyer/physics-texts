---
title: Fourier and Spectral Analysis
---

A side thread, separate from the three-level ladders: from the Fourier transform of a known signal to estimating the spectrum of a random one, and then to time–frequency maps and wavelets. It follows the seven stages of my Fourier and spectral analysis study plan. The explanations, examples, exercises and figures are original; chapter references are approximate, so check them against your editions.

Four formulas carry the whole subject, and each stage moves from one to the next:

$$
X(f)=\int x(t)\,e^{-i2\pi ft}\,dt, \qquad
X[k]=\sum_{n=0}^{N-1}x[n]\,e^{-i2\pi kn/N}, \qquad
P(f)=\sum_m r[m]\,e^{-i2\pi fm}, \qquad
W(a,b)=\frac{1}{\sqrt a}\int x(t)\,\psi^*\!\left(\frac{t-b}{a}\right)dt .
$$

The first is the transform of a known continuous signal; the second is what can be computed from samples; the third is the spectrum of a random signal, which can only be estimated; the fourth drops the assumption that the signal looks the same at all times. Each step costs something: sampling brings aliasing, randomness brings variance, and locality brings a resolution trade-off.

## Notebooks

| Stage | Notebook | Covers | Checkpoint before moving on |
|---|---|---|---|
| 1 | [Fourier series and the Fourier transform](01-fourier-series-transform.ipynb) | series to transform, Gibbs, the theorems, generalized functions and the shah, LTI systems, Parseval, the uncertainty principle, PSF and OTF | prove the convolution and shift theorems; transform a rectangle and a Gaussian |
| 2 | [Sampling, the DFT and the FFT](02-sampling-dft-fft.ipynb) | aliasing, the sampling theorem, the DFT and circular convolution, radix-2 FFT, leakage and windows, zero padding, scaling | explain every feature of the spectrum of a noisy, off-bin sinusoid |
| 3 | [Random signals and the PSD](03-random-signals-psd.ipynb) | stationarity, autocorrelation, Wiener–Khinchin, AR and MA examples, filtering and cross-spectra, autocorrelation estimators, bias and variance, units | show the two PSD definitions are equal |
| 4 | [Nonparametric estimation](04-nonparametric-estimation.ipynb) | periodogram bias and variance, Bartlett and Welch, Blackman–Tukey, multitaper, confidence intervals, Lomb–Scargle | pick an estimator and parameters for a target resolution |
| 5 | [Parametric estimation](05-parametric-estimation.ipynb) | rational spectra, Yule–Walker, maximum entropy, Levinson–Durbin, Burg, order selection, MA and ARMA, failure modes | derive Yule–Walker; fit and defend a model order |
| 6 | [Line spectra and high-resolution methods](06-line-spectra.ipynb) | signal and noise subspaces, the Cramér–Rao bound, MUSIC, ESPRIT, Capon, estimating the number of lines, arrays | resolve two close tones and compare with the Cramér–Rao bound |
| 7 | [Time-frequency analysis and wavelets](07-time-frequency-wavelets.ipynb) | STFT and spectrogram, constant-$Q$ tiling, the Morlet CWT and the cone of influence, wavelet power, MRA and the DWT, vanishing moments and sparsity | compare spectrogram, scalogram and DWT on a chirp and a transient |

The numerical experiments the study plan asks me to write myself appear as exercises with hints and expected results, not finished code.

## Books

| Book | Best used for | Stages |
|---|---|---|
| Bracewell, *The Fourier Transform and Its Applications* | theory of the transform, convolution, the impulse, sampling, intuition | 1, 2 (and 7) |
| Lyons, *Understanding Digital Signal Processing* | plain-language DFT, FFT, windows; read before the formal treatments | 2 |
| Kanasewich, *Time Sequence Analysis in Geophysics*; Robinson, *Physical Applications of Stationary Time Series* | applied time-series reading: correlation, Wiener filtering, prediction | 1–5 |
| Stoica & Moses, *Spectral Analysis of Signals* | the spine of the estimation stages | 3–6 |
| Kay, *Modern Spectral Estimation* | statistical theory of AR, ARMA and harmonic methods | 5, 6 |
| Marple, *Digital Spectral Analysis* | algorithms and practical behavior of AR, ARMA and harmonic methods | 5, 6 |
| Percival & Walden; Mallat; Daubechies; Torrence & Compo (suggested additions) | multitaper; wavelets; wavelet theory; practical wavelet analysis | 4, 7 |

## Where it fits in the study order

Stages 1 and 2 need only complex numbers and Fourier series, so they can start as early as wave 2, alongside [Level 2 M4](../../level-2/wave-2-first-formalism/08-m4-linear-odes-fourier.ipynb). Stage 3 wants the probability used in the thermo thread. Stage 6 uses the eigenvalue material of [Level 3 M2](../../level-3/wave-6-advanced-classical/65-l3-m2-tensors-eigenvalue-problems.ipynb). The [study order page](../../study-order.md) lists the thread as a side thread. At the study plan's pace of 6 to 8 hours a week, all seven stages take about 20 to 24 weeks; run as a side thread at about two hours a week alongside the main subjects, it stretches over most of the ladder.

## The test signal and the capstone

Build one synthetic record and reuse it at every stage: two close sinusoids, a slow chirp, a short transient and colored noise at a known level. Because the truth is known, every method can be judged against it, and the comparisons between stages become the main thing learned. Stage 7 uses such a signal for its figures.

**Capstone.** Analyze one real record end to end: check the sampling, choose a window or taper, estimate the spectrum with at least one method from each of stages 4, 5 and 6, add a time–frequency view from stage 7, and write one page saying which method you trust for which feature and why. A natural choice for my dissertation work is a time series from an astronomical camera (for example, the sky background or a guide star's centroid over a night), which brings in uneven sampling (Lomb–Scargle, stage 4) and the PSF–OTF pair of stage 1.

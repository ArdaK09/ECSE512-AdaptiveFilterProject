# ECSE512-AdaptiveFilterProject

## Opening/Running the **Python** Notebook

1) Create the python environment. *Must have python installed:* `python3 -m venv .venv`
2) Activate the environment
    - Windows
      - cmd: `.venv\Scripts\activate.bat`
      - Powershell: `.venv\Scripts\Activate.ps1`
    - Mac/Linux: `source .venv/bin/activate`
3) Download the required packages for the project `pip3 install -r requirements.txt`.
4) The above command should've installed jupyter which will run the notebook. To run the web interface: `jupyter notebook`
5) Navigate to your browser and select the file of interest: `LMS.ipynb` or `RLS.ipynb`, then from the menu bar select *Run All*.

The notebooks contain the implementation of each algorithm and generate its figures.

When you're done, leave the environment with `deactivate` and delete it with `rm -rf .venv` (PowerShell: `Remove-Item -Recurse -Force .venv`).

## Project Outline

The goal is to remove a narrowband interference `i[n]` from a wideband signal `s[n]`, when only their sum `x[n] = s[n] + i[n]` is observed and the two are uncorrelated. <br>
A fixed notch filter would work if the interference frequency were known, but in practice it is unknown and may change over time (e.g. in audio, communications or biomedical signals).
Instead, an adaptive filter learns the notch from `x[n]` alone.

This project implements the following adaptive line enhancer (ALE) [2], adapted with LMS and RLS:

```text
x[n] ──┬──────────────────────────────(-)──► e[n] ≈ s[n]   (the output)
       │                               ▲
       └─► z^(−nD) ─► FIR h[k,n] ──► î[n]
                     (adapted by LMS / RLS using e[n])
```

The FIR filter's goal is to predict the interference using its M+1 taps `h[0,n], ..., h[M,n]`. <br>
In the stationary tests, a white Gaussian noise signal `s[n]` is mixed with a fixed-frequency sinusoid `i[n]` to create the input `x[n]`.
The sinusoid's phase is drawn at random in each Monte Carlo run, so the learning curves are averaged over all starting phases.
Because of the delay, the white noise is uncorrelated with the filter's input, so the filter can only predict the correlated part of the signal (the interference) and outputs `î[n]`.
Subtracting `î[n]` suppresses the interference frequency, and the output `e[n]` is mostly `s[n]`.

Both algorithms update the taps to minimize the power of `e[n]`, and each has a memory parameter. <br>
LMS moves the taps toward the minimum-MSE (Wiener) solution [1] with the update <br> `h[k,n+1] = h[k,n] + μe[n] x[n−nD−k]`, where the step size `μ` sets how fast it adapts. <br>
RLS [1] solves a weighted least-squares problem at every sample, where the forgetting factor `λ` sets how far back it remembers. It converges much faster than LMS, but costs O(M²) per sample instead of O(M).

Besides the stationary tests, the filters are tested in two non-stationary cases: white noise with a sinusoid whose frequency changes over time, and special to the RLS filter, we test the performance of the filter with respect to the decorrelating delay `nD` with a .wav file containing the *Wilhelm Scream* as `s[n]` and a fixed-frequency sinusoid as `i[n]`.

For each case, we measure how the memory parameter (`μ` or `λ`), the number of taps `M+1`, the delay `nD` and, for RLS, the initialization `δ` affect the filter. We use two learning curves: the power of the output `e[n]`, and the power of the residual interference `i[n] − î[n] = e[n] − s[n]`.

## References

[1] S. Haykin, *Adaptive Filter Theory*, 4th ed. Upper Saddle River, NJ, USA: Prentice Hall, 2002.

[2] B. Widrow et al., "Adaptive noise cancelling: Principles and applications," *Proc. IEEE*, vol. 63, no. 12, pp. 1692–1716, Dec. 1975.

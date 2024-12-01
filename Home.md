# Advanced Signal Processing Utilities

This Python script provides advanced utilities for signal processing, including zero-padding, non-rotary cross spectrum calculation, and rotary cross spectrum analysis. These tools are essential for frequency-domain analysis in various scientific and engineering disciplines. Below is an overview of the key functions and their usage.

## Table of Contents

1. [Key Features](#key-features)
2. [Function Descriptions](#function-descriptions)
    - [zero_pad](#zero_pad)
    - [cross_spec](#cross_spec)
    - [rot_cross_spec](#rot_cross_spec)
3. [Dependencies](#dependencies)
4. [Usage](#usage)
5. [License](#license)

---

## Key Features

- **Zero Padding:** Dynamically pads a signal to the next power of 2 along a specified axis.
- **Non-Rotary Cross Spectrum:** Computes the cross spectrum and related metrics between two signals.
- **Rotary Cross Spectrum:** Analyzes rotary spectra, including inner and outer cross spectra, auto-spectra, and phase relationships.
- **Window Functions:** Supports various windowing techniques to improve spectral analysis.

---

## Function Descriptions

### zero_pad

Pads a given array along a specified axis with zeros, ensuring the length of the padded axis is a power of 2. This practice enhances computational efficiency during FFT computations by leveraging algorithms optimized for power-of-2 lengths, leading to faster execution and reduced memory overhead. This is useful for efficient FFT computations.

#### Parameters:
- `y` (ndarray): Input array to be padded.
- `ax` (int, optional): Axis along which to pad. Default is 0.

#### Returns:
- `yn` (ndarray): Zero-padded array.

#### Example:
```python
import numpy as np
from script_name import zero_pad

data = np.array([1, 2, 3, 4])
padded_data = zero_pad(data)
print(padded_data)
```

---

### cross_spec

Computes the non-rotary cross spectrum, a method for analyzing the relationship between two signals in the frequency domain. This technique is often used in contexts like oceanography and meteorology to study the coherence and phase differences between variables, such as temperature and pressure.

#### Parameters:
- `x` (ndarray): Independent variable, typically time or distance.
- `y1`, `y2` (ndarray): Signals to analyze.
- `win` (str, optional): Window function to apply (e.g., 'hanning', 'hamming').
- `pad` (bool, optional): If `True`, zero-pad signals. Default is `True`.
- `ax` (int, optional): Axis along which to compute the spectrum. Default is 0.

#### Returns:
- `freq` (ndarray): Frequency array.
- `py1y2` (ndarray): Cross spectrum.
- `cy1y2` (ndarray): Coincident spectrum.
- `qy1y2` (ndarray): Quadrature spectrum.
- `ay1y2` (ndarray): Cross amplitude spectrum.
- `py1`, `py2` (ndarray): Power spectra of `y1` and `y2`.
- `phase` (ndarray): Phase spectrum (in radians).
- `dofw` (float): Degrees of freedom weighting.

#### Example:
```python
freq, py1y2, cy1y2, qy1y2, ay1y2, py1, py2, phase, dofw = cross_spec(time, signal1, signal2, win='hanning')
```

---

### rot_cross_spec

Analyzes rotary spectra, which decompose oscillatory signals into circular components to differentiate between clockwise and counterclockwise motions. This includes computing inner and outer spectra, auto-spectra, and phase relationships, commonly applied in oceanography and meteorology to study fluid dynamics and wave interactions.

#### Parameters:
- `x` (ndarray): Independent variable.
- `y1`, `y2` (ndarray): Signals to analyze.
- `win` (str, optional): Window function to apply (e.g., 'hann', 'hamming').
- `pad` (bool, optional): If `True`, zero-pad signals. Default is `True`.
- `ax` (int, optional): Axis along which to compute the spectrum. Default is 0.

#### Returns:
- `freqs` (ndarray): Frequencies.
- `ipy1y2` (ndarray): Inner cross spectrum.
- `ipy1`, `ipy2` (ndarray): Inner power spectra.
- `iphase_y1y2` (ndarray): Inner phase spectrum.
- `opy1y2`, `opy2y1` (ndarray): Outer cross spectra.
- `opy1`, `opy2` (ndarray): Outer power spectra.
- `ophase_y1y2` (ndarray): Outer phase spectrum.
- `dofw` (float): Degrees of freedom weighting.

#### Example:
```python
freqs, ipy1y2, ipy1, ipy2, iphase, opy1y2, opy2y1, opy1, opy2, ophase, dofw = rot_cross_spec(time, signal1, signal2, win='hann')
```

---

## Dependencies

Ensure the following libraries are installed:
- `numpy`
- `scipy`

Install them via pip if necessary, ensuring you use compatible versions to avoid potential conflicts:
```bash
pip install numpy scipy
```

---

## Usage

1. Import the script and relevant libraries.
2. Prepare your signals as NumPy arrays.
3. Use the provided functions to analyze your signals.

---

## License

This script is provided under the MIT License. See the LICENSE file for details.


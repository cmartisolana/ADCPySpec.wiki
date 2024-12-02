# ADCPySpec Wiki

## Overview
**ADCPySpec** is a Python package designed for spectral analysis of Acoustic Doppler Current Profiler (ADCP) data. It provides tools for processing, analyzing, and visualizing the frequency content of oceanographic velocity measurements. ADCPySpec simplifies the workflow for spectral calculations and enhances understanding of oceanographic dynamics.

## Features
- **Spectral Analysis:** Perform Fast Fourier Transform (FFT)-based analysis on ADCP data.
- **Data Preprocessing:** Support for filtering, detrending, and gap-filling time series.
- **Visualization:** Generate plots for spectral densities, coherence, and phase.
- **Modularity:** Designed with extensible functions for custom workflows.

## Installation
To install ADCPySpec, clone the repository and use `pip` to install the dependencies:

```bash
# Clone the repository
git clone https://github.com/cmartisolana/ADCPySpec.git

# Navigate to the repository
cd ADCPySpec

# Install dependencies
pip install -r requirements.txt
```

## Getting Started
### Example Workflow
1. **Load ADCP Data:** Use your preferred method to load time series velocity data.
2. **Preprocess Data:** Apply filtering and detrending functions.
3. **Perform Spectral Analysis:** Use the package’s spectral tools for FFT.
4. **Visualize Results:** Generate plots of power spectral density (PSD) or coherence.

#### Sample Code:
```python
import adcpyspec as aps

# Example data
velocity = [...]  # Replace with your ADCP velocity data

# Preprocess data
velocity_cleaned = aps.detrend(velocity)

# Perform spectral analysis
spectrum = aps.fft_analysis(velocity_cleaned)

# Visualize spectrum
aps.plot_spectrum(spectrum)
```

## Contributing
Contributions are welcome! To contribute:
1. Fork the repository.
2. Create a feature branch.
3. Submit a pull request with detailed comments.

### Reporting Issues
Use the [GitHub Issues page](https://github.com/cmartisolana/ADCPySpec/issues) to report bugs or request features.

## License
ADCPySpec is licensed under the [MIT License](https://github.com/cmartisolana/ADCPySpec/blob/main/LICENSE).

## Contact
For inquiries, contact the repository maintainer through the [GitHub profile](https://github.com/cmartisolana).
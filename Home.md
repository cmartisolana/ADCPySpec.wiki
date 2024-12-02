# ADCPySpec

## Overview
**ADCPySpec** is a Python package designed for spectral analysis of Acoustic Doppler Current Profiler (ADCP) data. It provides tools for processing, analyzing, and visualizing the frequency content of oceanographic velocity measurements. ADCPySpec simplifies the workflow for spectral calculations and enhances understanding of oceanographic dynamics.

## Features
- **Spectral Analysis:** Perform Fast Fourier Transform (FFT)-based analysis on ADCP data.
- **Data Preprocessing:** Support for filtering, detrending, and gap-filling time series.
- **Visualization:** Generate plots for spectral densities, coherence, and phase.
- **Modularity:** Designed with extensible functions for custom workflows.

## Installation Guide

### Installation Guide for ADCPySpec

#### Prerequisites

Before installing the `ADCPySpec` package, ensure you have the following software installed:

- Python 3.6 or higher: You can download Python from [https://www.python.org/downloads/](https://www.python.org/downloads/).
- Git (optional, for cloning the repository): You can install Git from [https://git-scm.com/](https://git-scm.com/).

#### Installation Steps

You can install the `ADCPySpec` package by following these steps:

1. **Clone the Repository (Optional)**

   If you want to work with the latest version from the source code, clone the repository from GitHub:

   ```bash
   git clone https://github.com/cmartisolana/ADCPySpec.git
   cd ADCPySpec
   ```

2. **Install Using `setup.py`**

   To install the package and its dependencies, run the following command from the root of the repository:

   ```bash
   pip install .
   ```

   Alternatively, if you want to install the package in **editable mode** (useful for development purposes):

   ```bash
   pip install -e .
   ```

3. **Install from PyPI (Future Option)**

   Once the package is available on PyPI, you can install it using:

   ```bash
   pip install ADCPySpec
   ```

#### Dependencies

The package requires the following dependencies, which will be installed automatically:

- `numpy`: Fundamental package for numerical computations in Python.
- `scipy`: Scientific library for Python used for signal processing.
- `pytest`: Testing framework used for unit testing.

#### Usage

After installation, you can use the package in your Python projects by importing the necessary classes:

```python
from ADCPySpec.spectrum_processor_script import SpectrumProcessor
from ADCPySpec.helmholtz_processor_script import HelmholtzProcessor

# Example usage
x = np.linspace(0, 10, 100)
y1 = np.sin(x)
y2 = np.cos(x)
processor = SpectrumProcessor(x, y1, y2)
```

If you installed the package using the `console_scripts` entry point, you can also use the command-line tool:

```bash
adcpy_spec
```

#### Running Tests

The package includes unit tests using `pytest`. To run the tests, navigate to the root directory and use:

```bash
pytest tests/
```

This will execute all the test cases in the `tests` directory to ensure that everything is working correctly.

#### Uninstallation

To uninstall the package, use the following command:

```bash
pip uninstall ADCPySpec
```

#### Troubleshooting

- **Missing Dependencies**: If you encounter errors related to missing dependencies, ensure that you have installed all the required packages by running:
  ```bash
  pip install -r requirements.txt
  ```

- **Permission Issues**: If you encounter permission errors, try using `pip` with the `--user` flag:
  ```bash
  pip install . --user
  ```

- **Python Version Compatibility**: Ensure you are using Python 3.6 or higher. You can check your Python version with:
  ```bash
  python --version
  ```

#### Additional Notes

- **Virtual Environment**: It is highly recommended to use a virtual environment to manage dependencies. You can create a virtual environment with:
  ```bash
  python -m venv venv
  source venv/bin/activate  # On Windows use `venv\Scripts\activate`
  ```

- **Updating the Package**: If you need to update the package after changes have been made:
  ```bash
  git pull
  pip install . --upgrade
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
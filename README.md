# Financial Time Series Forecasting: A Comparative Analysis of ESN and LSTM Networks

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/release/python-380/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)](https://tensorflow.org)

## Overview
This repository contains the complete source code and analytical framework for our research paper evaluating the predictive performance of **Echo State Networks (ESN)** versus **Long Short-Term Memory (LSTM)** networks in forecasting global stock market indices. 

The framework is engineered for robust financial time-series forecasting across multiple horizons (e.g., 1-day, 5-day, and 22-day ahead) and variance scales (V1, V5, V10). It employs rigorous statistical testing to ensure the validity, stability, and economic significance of the predictive models.

## Key Features
* **Advanced Preprocessing:** Automated data cleaning, outlier detection (IQR), stationarity assessment (Rolling Mean/Std), and Min-Max normalization.
* **Horizon-Specific Architectures:** * Customized LSTM networks (incorporating Bidirectional layers for long horizons).
    * Computationally efficient Echo State Networks (ESN) with tunable reservoir dynamics.
* **Robust Validation:** Walk-forward (rolling-window) validation strategy mimicking real-world trading scenarios.
* **Comprehensive Statistical Evaluation:**
    * **Standard Metrics:** RMSE, MAE, MAPE, SMAPE, and Directional Accuracy (DA).
    * **Advanced Significance Tests:** * **Diebold-Mariano (DM) Test** (with Newey-West variance correction).
        * **Clark-West Test** for nested models.
        * **Model Confidence Set (MCS)** procedure.
        * **Encompassing Test** via OLS regression.
        * **Pesaran-Timmermann (PT) Test** for directional predictability.
    * **Dynamic Superiority:** Rolling DM tests to capture regimes where one model statistically outperforms the other.


Contact
For any questions regarding the methodology, statistical tests, or the engineering of this forecasting framework, please open an issue in this repository or contact the corresponding author via the email provided in the paper.

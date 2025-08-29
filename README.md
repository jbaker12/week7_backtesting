# Algorithmic Trading System with Momentum Features

## Project Overview

This project is a Python-based simulation of an automated trading system. It uses an XGBoost model to predict the daily price direction of WTI crude oil and executes trades based on a risk-adjusted strategy.

* **Predictive Model:** Uses an XGBoost classifier with momentum features derived from a **40/80-day EMA crossover**.
* **Backtesting:** Simulates trading on a 2025 hold-out dataset to evaluate performance.
* **Risk Management:** Implements "Conservative" and "Aggressive" strategies by acting on the model's prediction probabilities.

---
## File Structure

* `algorithmic_trading_notebook.ipynb`: The main Google Colab notebook with all code.
* `research_report.pdf`: The detailed project report.
* `/data/`: Contains all required `.csv` data files.

---
## How to Run in Google Colab

1.  **Upload Files:** Place the `.ipynb` notebook and the `/data` folder into a single directory in your Google Drive.

2.  **Update Prefix:** Update the value of `prefix` to match the path of the source data

3.  **Open Notebook:** Right-click the `.ipynb` file in Google Drive and open it with Google Colaboratory.

4.  **Update File Path (Important):** In the notebook's **Setup Cell**, you must update the `prefix` variable to the correct file path of your `/data` folder.
    ```python
    # Update this path to match your Google Drive
    prefix = "/content/drive/MyDrive/path/to/your/data"
    ```

4.  **Run All:** Mount your Google Drive when prompted, then select **Runtime > Run all** from the menu. The notebook will execute and produce the model evaluation and portfolio performance graphs at the end.

---
## AI Assistant Usage

An AI assistant (Google's Gemini) was used for debugging errors (`ColumnNotFoundError`) and generated this README.md
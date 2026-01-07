# Financial Time Series Modeling: Stock Price Prediction & FX Trading Agent

## Overview
This repository contains two complementary financial modeling projects focused on
time series forecasting and decision-making under uncertainty:

1. **Stock Price Prediction using Deep Learning**
2. **Foreign Exchange (FX) Trading using Reinforcement Learning**

The projects demonstrate applied machine learning, deep learning, and
reinforcement learning techniques in a financial context.

---

## Project 1: Stock Price Prediction Using Deep Learning

### Problem Statement
Financial markets exhibit complex temporal patterns driven by historical prices,
trends, and volatility. Accurately forecasting future price movements can support
better analytical insights and risk-aware decision-making.

This project explores whether historical price data can be leveraged to predict
short-term future closing prices using neural networks.

### Data
- Historical OHLC (Open, High, Low, Close) time series
- Multi-year price history with intraday granularity

**Data Confidentiality Notice**  
The dataset used in this project was obtained through paid and protected sources
and cannot be shared publicly. As a result:
- Raw data files are not included in this repository
- All data preprocessing, feature engineering, and modeling code is fully shown
- The project can be reproduced with any equivalent financial time series dataset

### Methodology
- Time series sequencing with sliding windows
- Feature scaling using standardization
- Neural network models with dense layers and L2 (ridge) regularization
- Multi-step ahead price prediction

### Evaluation
- Train–test split on historical sequences
- Mean Squared Error (MSE)
- R² score to assess explanatory power
- Comparison against baseline models

### Key Takeaways
- Neural networks captured non-linear price dynamics effectively
- Regularization helped reduce overfitting
- Model performance degraded predictably during high-volatility periods

---

## Project 2: FX Trading Strategy Using Reinforcement Learning

### Problem Statement
Rather than predicting prices directly, reinforcement learning enables an agent
to learn optimal trading decisions by interacting with a market environment.

This project trains a reinforcement learning agent to learn a swing-trading
strategy in the FX market.

### Environment Design
- Custom OpenAI Gym–style environment
- Observation window of recent normalized price features
- Discrete action space: Hold, Long, Short
- Reward based on realized profit and loss with stop-loss and take-profit logic

### Modeling Approach
- Proximal Policy Optimization (PPO)
- Implemented using Stable-Baselines3
- Policy trained over multiple episodes on historical FX data

### Evaluation Metrics
- Cumulative return
- Win rate
- Number of trades executed
- Equity curve analysis

### Results (Example)
- Positive cumulative returns over evaluation period
- Demonstrated ability to learn consistent trading behavior
- Performance sensitive to reward shaping and transaction assumptions

**Disclaimer**  
This project is for educational and analytical purposes only and does not
represent a deployable or production-ready trading strategy.

---

## Tools & Technologies
- Python
- Pandas, NumPy
- TensorFlow / Keras
- Scikit-learn
- OpenAI Gym
- Stable-Baselines3
- Jupyter Notebook

---


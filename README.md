# NBA Player Points Prediction

A data science project demonstrating end-to-end machine learning workflow for predicting NBA player scoring using real game data.

## Overview

This project showcases:

- **Data Collection**: NBA game logs via `nba_api`
- **Feature Engineering**: Lagged stats, opponent defense ratings, game context
- **Time-based Validation**: Proper train/test split to avoid data leakage
- **Model Comparison**: 11 different regressors (Random Forest, XGBoost, Neural Networks, etc.)
- **Error Analysis**: Residual examination, feature importance, worst predictions

## Results

All models achieved high MAE (~5-7 points), reflecting the inherent difficulty of predicting player performance with limited features. This is a **realistic outcome** showing the importance of:

- Domain knowledge (injury status, rest, matchups matter)
- Feature richness
- Managing expectations in real-world modeling

## Key Learnings

✅ How to avoid data leakage with time-based splits  
✅ Systematic model comparison methodology  
✅ Honest interpretation of results & limitations  
✅ Full ML workflow from data → insights

## Getting Started

```bash
# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook notebooks/NBAPlayerProp.ipynb

# Change player/season at the top of the notebook
PLAYER_NAME = "Your Player"
SEASON = "2025-26"
```

## Project Structure

```
├── notebooks/         # Jupyter notebooks for analysis
├── src/               # Reusable Python modules
├── data/              # Data storage (not tracked in git)
├── results/           # Output plots & results
└── requirements.txt   # Python dependencies
```

## Next Steps

To improve predictions:

1. Add injury data (nba_api or ESPN)
2. Include betting lines (Vegas insights)
3. Add rest days, back-to-backs, travel
4. Try advanced techniques: ensembling, neural networks with time series
5. Predict multiple outcomes (assists, rebounds, etc.)

## Author

[Your Name] | Data Science | [Your GitHub/Portfolio]

---

**Note**: This project demonstrates real-world modeling challenges. Perfect accuracy isn't always possible, and understanding _why_ predictions fail is often more valuable than high scores with limited data.

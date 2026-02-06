# NBA Player Points Prediction

A data science project demonstrating end-to-end machine learning workflow for predicting NBA player points in a single game using real game data.

## Overview

This project showcases:

- **Data Collection**: NBA game logs via `nba_api`
- **Feature Engineering**: Lagged stats, opponent defense ratings, game context
  - Uses only pre-game available features
  - Uses rolling stats shifted by 1 game (no leakage)
- **Time-based Validation**: Proper train/test split to avoid data leakage
- **Model Comparison**: Multiple regressors with systematic evaluation
- **Error Analysis**: Residual examination, feature importance, worst predictions

## Results

Models achieved MAE around ~5–7 points. This reflects the inherent difficulty of predicting NBA scoring from a small sample and limited features. This is a realistic outcome showing the importance of:

- Domain knowledge (injury status, rest, matchups matter)
- Feature richness
- Sample size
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
├── README.md          # This file
├── requirements.txt   # Python dependencies
└── .gitignore         # Git ignore rules
```

## Next Steps

To improve predictions:

1. Add injury data (nba_api or ESPN)
2. Include betting lines (Vegas insights)
3. Add travel
4. Predict multiple outcomes (assists, rebounds, etc.)

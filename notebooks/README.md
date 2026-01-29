# Premier League Player Analytics & Similarity Engine

## Overview
This project applies modern football analytics techniques to analyze Premier League players from the 2023–24 season.
Using expected goals (xG), non-penalty expected goals (npxG), progression metrics, and cosine similarity, the project evaluates player efficiency, visualizes playing styles, and identifies statistically similar players in a scouting-style framework.

The focus is on interpretability, role-based analysis, and realistic player comparisons rather than black-box models.

---

## Key Features
- Finishing efficiency analysis using xG and non-penalty xG
- Identification of overperforming and underperforming players
- Player style visualization using normalized radar charts
- Two-player and three-player role comparisons
- Player similarity engine using cosine similarity
- Position-aware similarity to prevent unrealistic cross-role comparisons

---

## Visual Highlights

### Top Premier League Players by xG per 90
![Top 10 PL Players by xG per 90](visuals/top_10_PL_players_by_xG_per_90.png)

### Finishing Efficiency: Goals vs Expected Goals (xG)
![Goals vs Expected Goals per 90](visuals/Goals_vs_Expected_Goals_per_90.png)

### Finishing Efficiency with Highlighted Players
![Goals vs xG Highlighted](visuals/Goals_vs_xG_(Highlighted).png)

### Player Style Profile: Mohamed Salah
![Mohamed Salah Player Profile Radar](visuals/Mohamed_Salah_Player_profile_radar.png)

### Player Role Comparison (2 Players)
![2 Player Radar](visuals/2_player_radar.png)

### Player Role Comparison (3 Players)
![3 Player Radar](visuals/3_player_radar.png)

---

## Project Structure

data/
- pl_2023_24_player_stats.csv

notebooks/
- 01_xg_efficiency_analysis.ipynb
- 02_player_profiles_radar.ipynb
- 03_player_similarity_engine.ipynb

visuals/
- exported plots and figures

requirements.txt  
README.md

---

## Notebooks Overview

### 01_xg_efficiency_analysis.ipynb
- xG vs Goals analysis
- Non-penalty xG refinement
- Identification of finishing efficiency patterns
- Highlighted overperformers and underperformers

### 02_player_profiles_radar.ipynb
- Normalized radar charts for player profiling
- Single-player, two-player, and three-player comparisons
- Role-based interpretation of attacking styles

### 03_player_similarity_engine.ipynb
- Feature scaling and cosine similarity
- Player-to-player similarity search
- Position-aware similarity for realistic comparisons
- Validation across attackers, midfielders, and defenders

---

## Technologies Used
- Python
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

---

## Dataset
Premier League 2023–24 player statistics (FBref-style aggregated data).

---

## Future Improvements
- Role-based clustering of players
- Defender-specific similarity models
- Interactive visualizations using Plotly or Streamlit
- Multi-season player comparisons

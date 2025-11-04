# NFL Survivor Pool - Contrarian Pick Analysis

**Data Foundations for AI/ML - Final Project**

## Project Overview

This project analyzes NFL survivor pool data to identify optimal contrarian picks using a data-driven approach. In a survivor pool, participants select one NFL team to win each week, with the constraint that each team can only be picked once per season. The strategic challenge: when the consensus pick loses, those who chose differently gain a significant competitive advantage.

### Problem Statement

Given historical pick data from 33 active survivors through Week 9 and Vegas odds for Week 10, can we predict the consensus pick and recommend an optimal contrarian strategy to maximize survival probability?

### Solution Approach

This analysis combines survivor pool constraints with Vegas betting odds to:
1. Identify which teams remain available for each survivor
2. Predict the consensus pick based on Vegas favorites and availability
3. Recommend the optimal "second choice" to avoid elimination with the crowd

## Key Findings

**Predicted Consensus Pick:** Minnesota Vikings (MIN)
- Vegas spread: -7.0 (7-point favorite)
- Available to 97% of active survivors
- Highest pick probability score: 6.79

**Recommended Contrarian Pick:** New York Giants (NYG)
- Vegas spread: -6.5 (6.5-point favorite)
- Available to 100% of survivors
- Strong favorite with lower expected adoption

**Strategic Advantage:** If the Vikings lose, approximately 32 of 33 survivors would be eliminated, while contrarian pickers advance.

## Methodology

### 1. Data Collection
- Survivor pool standings through Week 9 (33 active participants)
- Week 10 Vegas odds and point spreads from multiple sportsbooks
- NFL team abbreviations and matchup data

### 2. Data Cleaning and Wrangling
- Parsed CSV export from survivor pool website
- Cleaned column names and removed trailing spaces
- Separated active survivors from eliminated participants
- Handled missing values (Week 10 picks not yet revealed)

### 3. Constraint Analysis
- Identified all 32 NFL teams
- Calculated used teams (Weeks 1-9) for each survivor
- Computed available teams for each survivor (32 - used teams)

### 4. Predictive Modeling
- Created "Pick Score" metric: `|Spread| × (Availability % / 100)`
- Ranked teams by likelihood of being picked
- Identified consensus pick with highest score

### 5. Prescriptive Recommendation
- Filtered Vegas favorites by individual survivor availability
- Ranked contrarian options by spread strength
- Recommended optimal second choice to maximize survival advantage

## Technologies Used

- **Python 3.12.4**
- **pandas** - Data manipulation and analysis
- **numpy** - Numerical computing
- **Jupyter Notebook** - Interactive analysis environment

## Project Structure

```
data_foundations_final_project/
├── data/
│   └── survivor_pool_week9.csv      # Survivor pool standings through Week 9
├── notebooks/
│   └── survivor_pool_analysis.ipynb # Main analysis notebook
├── README.md                         # Project documentation
└── requirements.txt                  # Python dependencies
```

## Getting Started

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)
- Jupyter Notebook

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/data_foundations_final_project.git
cd data_foundations_final_project
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook
```

4. Open `notebooks/survivor_pool_analysis.ipynb` and run all cells

## Usage

The analysis notebook performs the following steps:
1. Loads survivor pool data from CSV
2. Cleans and validates the data
3. Calculates available teams for each active survivor
4. Integrates Week 10 Vegas odds
5. Predicts the consensus pick
6. Recommends optimal contrarian picks

To analyze for a different player, modify the `my_player` variable in the recommendation section.

## Results Summary

The analysis successfully predicted that the Minnesota Vikings would be the consensus Week 10 pick, with 97% of survivors having them available. The recommended contrarian strategy was to pick the New York Giants (-6.5 point favorite), providing similar win probability with significantly lower pool adoption.

**Risk-Reward Analysis:**
- If Vikings win: Survive with a strong backup pick
- If Vikings lose: Survive while ~97% of the pool is eliminated

## Author

Max Gemereth

## Acknowledgments

Data and Programming Foundations for AI/ML Certificate Program

## License

[Add license information if applicable]

---

*This project is submitted in partial fulfillment of the requirements for the Data and Programming Foundations for AI/ML certificate.*

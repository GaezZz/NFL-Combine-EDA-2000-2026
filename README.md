# NFL Combine EDA & Draft Prediction (2000–2026) — Skill Positions (WR, CB, RB)

Exploratory Data Analysis and predictive modeling of NFL Combine data from 2000 to 2026, specifically scoped to perimeter and skill positions (**Wide Receivers**, **Cornerbacks**, and **Running Backs**) to maintain biomechanical homogeneity and avoid scale distortion across incompatible player archetypes.

Using `Drafted` as the binary target variable, this project investigates how physical measurements, combine drill performance, and position-specific profiles influence a prospect's likelihood of being selected in the NFL Draft.

### Key Focus Areas
- **Scoped Position Filtering:** Focusing on `WR`, `CB`, and `RB` prospects to preserve categorical position context while comparing athletically comparable roles.
- **Drafted vs. Undrafted Comparison:** Evaluating differences in sprint speed (`40-yd Dash`), lower-body explosiveness (`Vertical Jump`, `Broad Jump`), agility (`3-Cone Drill`, `20-yd Shuttle`), strength (`Bench Press`), and anthropometrics (`Height`, `Weight`).
- **Statistical & Distribution Analysis:** Examining skewness, kurtosis, multicollinearity between physical drills, and the impact of position-grouped median imputation on `DNP` (Did Not Participate) records.
- **Feature Engineering & Preprocessing:** Handling outliers, applying categorical encoding (`One-Hot Encoding`), and scaling features to prepare clean inputs for classification models.

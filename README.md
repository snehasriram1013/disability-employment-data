# U.S. State-Level Disability Employment Dataset

This repository contains state-level statistics on population estimates, labor force participation, and employment rates for working-age individuals with disabilities across the United States. It also contains an associated README.md describing the data.

## Repository Structure

```text
.
├── README.md
└── disability_employment_by_state.csv

## Data Dictionary

| Column Name | Data Type | Units / Range | Description |
| :--- | :--- | :--- | :--- |
| `state` | String | Plain Text | Full name of the U.S. state. |
| `year` | Integer | YYYY | Calendar year to which the data refers |
| `labor_force_participation_rate` | Float | Percentage (`0.0–100.0`) | Percentage of working-age people with disabilities in the labor force. |
| `employment_rate` | Float | Percentage (`0.0–100.0`) | Percentage of working-age people with disabilities who are employed. |
| `population_with_disability` | Integer | Count (`≥ 0`) | Estimated total number of individuals with a disability in the state. |
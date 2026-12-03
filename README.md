# Analyzing Students' Mental Health

*Completed as a part of DataCamp's Associate Data Analyst in SQL career track.*

**[View Full Project on Kaggle](https://www.kaggle.com/code/dimanazli/analyzing-students-mental-health)**

## Project Overview

This project explores students' mental health at a Japanese international university, using survey data collected in 2018.

Building on the original DataCamp project, the analysis investigates the relationships between depression, social connectedness, and acculturative stress. It also examines differences between international and domestic students and explores how mental health indicators vary with length of stay.

**Research Question:** How are depression, social connectedness, and acculturative stress related among international students, and how do these indicators vary with length of stay?

## Dataset

The Students' Mental Health Dataset contains 286 student records and 50 variables, covering students' backgrounds, academic information, and mental health indicators.

Key variables include:
- `inter_dom`: Student type (international or domestic).
- `stay`: Length of stay in years.
- `todep`: Depression score (PHQ-9).
- `tosc`: Social connectedness score (SCS).
- `toas`: Acculturative stress score (ASISS).

## Tools & Technologies

- Python
- SQL (SQLite)
- Pandas
- Matplotlib
- Seaborn

## Analysis & Key Findings

The project combines the original SQL analysis with further statistical exploration using Python.

The analysis examines mental health indicators across different lengths of stay, compares depression scores between international and domestic students, and investigates relationships between depression, social connectedness, and acculturative stress.

Key findings include:

- Stronger social connectedness was associated with lower depression scores (correlation: -0.55).
- Higher acculturative stress was associated with higher depression scores (correlation: 0.39).
- Social connectedness and acculturative stress showed a negative association (correlation: -0.56).
- Domestic students showed a slightly higher median depression score than international students, although the distributions overlapped considerably.
- Depression scores varied across length-of-stay groups, but the small sample sizes in some groups limit interpretation.

## Visualizations

### Social Connectedness vs. Depression
![Social Connectedness vs Depression](charts/social_connectedness_vs_depression.png)

### Acculturative Stress vs. Depression
![Acculturative Stress vs Depression](charts/acculturative_stress_vs_depression.png)

### Correlation Between Mental Health Indicators
![Mental Health Correlation Heatmap](charts/mental_health_correlation_heatmap.png)

## Limitations

The dataset represents students from a single university, and the uneven distribution of international students across length-of-stay groups limits the reliability of some comparisons. Additionally, the observational nature of the survey does not establish causal relationships.

---

**For the complete SQL queries, data exploration, visualizations, detailed interpretations, and conclusions, visit the [full Kaggle notebook](https://www.kaggle.com/code/dimanazli/analyzing-students-mental-health).**

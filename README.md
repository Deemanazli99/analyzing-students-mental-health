# Analyzing Students' Mental Health

*Completed as a part of DataCamp's Associate Data Analyst in SQL career track.*

**[View Full Project on Kaggle](https://www.kaggle.com/code/dimanazli/analyzing-students-mental-health)**

<img width="945" height="522" alt="__results___1_0" src="https://github.com/user-attachments/assets/7d0e480a-7069-4850-af19-c90e4d51c4ac" />


## Project Overview

This project explores students' mental health at a Japanese international university, using survey data collected in 2018.

Building on the original DataCamp project, the analysis investigates the relationships between depression, social connectedness, and acculturative stress. It also examines differences between international and domestic students and explores how mental health indicators vary with length of stay.

**Research Question:** How are depression, social connectedness, and acculturative stress related among international students, and how do these indicators vary with length of stay?

## Dataset

The Students' Mental Health Dataset contains 286 student records and 50 variables, covering students' backgrounds, academic information, and mental health indicators. After removing 23 empty or duplicate rows, 263 students remain for the analysis.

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

-Stronger social connectedness was associated with lower depression scores (correlation: -0.56).
-Higher acculturative stress was associated with higher depression scores (correlation: 0.40).
-Social connectedness and acculturative stress showed a negative association (correlation: -0.56).
-Domestic students showed a slightly higher median depression score than international students, although the distributions overlapped considerably.
-Among international students with 1 to 4 years of stay, average depression scores rose slightly from the first to the third year and fell in the fourth. Groups with five or more years contain only one to three students each, so no reliable pattern can be identified for them.


## Visualizations

### Social Connectedness vs. Depression

<img width="890" height="590" alt="__results___23_0" src="https://github.com/user-attachments/assets/6b4c755e-648f-4442-a35f-c88d6b1cc71d" />


### Acculturative Stress vs. Depression

<img width="889" height="590" alt="__results___26_0 (1)" src="https://github.com/user-attachments/assets/f4c70ed0-9560-4565-a10d-5d82547643dd" />


### Correlation Between Mental Health Indicators

<img width="756" height="590" alt="__results___35_0" src="https://github.com/user-attachments/assets/b0719b05-2b57-4c11-9e32-fbe952c16bcd" />


## Limitations

The dataset represents students from a single university, and the uneven distribution of international students across length-of-stay groups limits the reliability of some comparisons. Additionally, the observational nature of the survey does not establish causal relationships.

---
## Project Notebook

**For the complete SQL queries, data exploration, visualizations, detailed interpretations, and conclusions, visit the [full Kaggle notebook](https://www.kaggle.com/code/dimanazli/analyzing-students-mental-health).**
- The notebook is also in this repository: analyzing-students-mental-health.ipynb

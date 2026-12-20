# Student Performance Analysis

Analysis of academic performance for 395 secondary-school students, focusing on how school absences and other factors relate to final grades.

## Objective
Find patterns in student grades, test whether absences are linked to final results, and suggest practical actions for improving student outcomes.

## Dataset
- Source: [dataset name, author and Kaggle link]
- 395 students, 33 columns: demographics, family background, study habits, absences, and three grades (G1, G2, G3)
- Grades are scored out of 20

## Workflow
1. Loaded and inspected the data (shape, types, missing values, duplicates)
2. Validated and cleaned it: no missing values or duplicates, grades within 0-20, labels consistent
3. Found 38 students with a final grade of 0 and no absences; analysed absences with and without them (357 students remain)
4. Created avg_grade, result (Pass if G3 >= 10) and absence_band (0, 1-5, 6-10, 11+)
5. Analysed grades by absences, study time, past failures and other factors
6. Visualised the results and wrote insights and recommendations

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, Google Colab

## Key findings
- Average final grade falls from 12.6 (no absences) to 10.2 (11+ days absent). The correlation is weak and negative (about -0.21).
- All 38 students with a final grade of 0 had no absences. Including them hides the absence pattern (correlation about 0.03).
- Past failures are the strongest factor: average G3 drops from 11.9 (none) to 8.3 (three failures).
- Study time and plans for higher education show small positive effects.
- 67.1% of all students pass (G3 >= 10); about 74% of those who sat the final exam pass.

## Recommendations
- Flag students after about 5 absences for a mentor conversation.
- Give priority support to students with past failures.
- Follow up students whose grades fall between G1, G2 and G3.
- Offer supervised study sessions for students who study under 5 hours a week.

## Limitations
- Findings show association, not cause.
- Data covers two schools, so results may not apply elsewhere.

## Repository structure
```
cognevance_StudentPerformanceAnalysis/
├── README.md
├── data/
│   ├── student_data.csv
│   └── student_data_clean.csv
├── notebooks/
│   └── student_performance_analysis.ipynb
└── reports/
    ├── Student_Performance_Report.pdf
    └── figures/
```

## Author
Rutuja Jadhav

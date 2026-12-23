# student-performance-eda
# Student Performance EDA

An exploratory data analysis of the **Student Performance** dataset (`student-mat.csv`) looking at how study habits and past grades relate to final student outcomes (`G3`).

## Objectives
- Explore how study time, absences, and previous grades (`G1`, `G2`) relate to final grades (`G3`).
- Identify which groups of students may need extra academic support.

## Workflow (Pseudocode)
1. Load `student+performance.zip` and extract `student-mat.csv`
2. Inspect dataset shape and check for missing values
3. Compute correlations between numeric features and final grade (`G3`)
4. Visualize `G3` distribution and `G3` across `studytime` groups
5. Summarize key findings and limitations

## Key Findings
- **Final grades (`G3`) distribution:** Most students score in the middle range, while a small group gets very low scores (including zeros) and needs early attention.
- **Strongest correlations with `G3`:** Previous period grades (`G1` and `G2`) show the strongest positive correlation with `G3`.
- **Study time effect:** Students who spend more weekly time studying tend to have a slightly higher median final grade.

## Limitations
- Correlation does not prove causation.
- This analysis only covers the math course table (`student-mat.csv`).

## Notebook
- [View `student_performance_eda.ipynb` on GitHub](https://github.com/ishig1/student-performance-eda/blob/main/student_performance_eda.ipynb)
  

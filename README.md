# Predicting Housing Prices — Ames, Iowa

**Leanne M. Zapton** · Data Engineering coursework project, 2026

## Business question
Can additional property characteristics improve residential sale-price predictions beyond a two-variable baseline?

## My contribution
I did not write the Python code. My role was to guide the analysis, identify property characteristics to investigate, evaluate data quality, compare model results, and interpret and document findings. The notebook contains the supporting Python implementation, not a claim of independent programming proficiency.

## Analysis workflow
- Examined 100 training records (82 fields), inspected data types and checked missing values.
- The analysis used Python, pandas, NumPy and Matplotlib to explore relationships between property characteristics and sale price.
- Correlation analysis informed predictor selection; three multiple linear regression models were compared using scikit-learn.
- Tested each model on a separate set of 100 housing records. Evaluated performance using R² and mean absolute error (MAE).

## Results on the independent test data

| Model | Predictors | R² | MAE |
| --- | ---: | ---: | ---: |
| Baseline | 2 | 0.575 | $37,255 |
| Expanded property characteristics | 5 | 0.718 | $29,090 |
| Expanded property and basement characteristics | 7 | 0.732 | $27,893 |

The seven-predictor model reduced test MAE by approximately **25.1%** relative to the baseline. The largest improvement came from adding living area, construction year and lot size. Basement characteristics provided a smaller additional improvement.

## Skills demonstrated
Data exploration, data validation, feature selection, comparative analysis, interpretation of model performance, visualization and technical communication.

## Limitations and next steps
The analysis uses small, course-provided samples. The model is illustrative rather than a production valuation system. Further validation on larger and more representative data, including market and neighborhood factors, would be needed before practical use.

## View the notebook
[Open the analysis notebook](housing_price_analysis.ipynb) for the Python code, charts and saved analytical outputs. The portfolio copy omits raw record previews and assignment instructions. The original training (`houseSmallData.csv`) and test (`jtest.csv`) files are not included; access to those files is required to rerun the notebook. Dependencies: Python 3, pandas, NumPy, Matplotlib and scikit-learn.

## Data attribution
The project uses course-provided samples derived from Dean De Cock, *Ames, Iowa: Alternative to the Boston Housing Data as an End of Semester Regression Project*, Journal of Statistics Education, 19(3), 2011. The instructor baseline is credited in the notebook. Confirm permission to publish the course-derived material before making this portfolio public.

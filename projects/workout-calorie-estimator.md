# Workout Calorie Estimator

**Regression · Predictive Analytics · Streamlit · FastAPI**

[Portfolio home](../README.md)

A regression project that estimates the calorie value recorded for a workout session from exercise and member attributes.

![Workout estimator interface](../assets/workout-calorie-estimator/streamlit-interface.png)

![Reported model evaluation and permutation feature importance](../assets/workout-calorie-estimator/model-evaluation.svg)

## Implementation

- Dataset exploration and preprocessing.
- Regression-model comparison and a Linear Regression pipeline.
- Error analysis by workout type.
- Permutation feature-importance analysis.
- Streamlit prediction interface and FastAPI endpoint.
- Jupyter notebook and saved model artifact.

## Reported evaluation

| Metric | Test result |
|---|---:|
| MAE | 30.27 calories |
| RMSE | 40.57 calories |
| R² | 0.980 |

**Important caveat:** the test split was viewed during model comparison and feature-importance analysis. These metrics are exploratory and may be optimistic. A new untouched holdout set is needed for a stronger final evaluation.

The model estimates values recorded in the supplied dataset; it does not measure a person's actual energy expenditure or provide medical advice.

**Stack:** Python, Pandas, NumPy, Scikit-learn, Linear Regression, permutation importance, Streamlit, FastAPI.

**Demo:** screenshot and case study; no verified live deployment.  
**Source:** private repository.

### فارسی

این پروژه ابزار تخمین کالری ثبت‌شده برای جلسه تمرین را با مدل رگرسیون توسعه می‌دهد. رابط Streamlit و API مبتنی بر FastAPI نیز دارد. نتایج گزارش‌شده شامل MAE برابر ۳۰.۲۷، RMSE برابر ۴۰.۵۷ و R² برابر ۰.۹۸۰ است.

چون مجموعه آزمون هنگام مقایسه مدل و تحلیل اهمیت ویژگی‌ها مشاهده شده، این اعداد قطعی نیستند و باید با داده آزمون مستقل دوباره ارزیابی شوند. مدل مقدار ثبت‌شده در دیتاست را تخمین می‌زند، نه مصرف انرژی واقعی بدن را.

می‌توان مدل‌های تخمین مشابه را برای داده‌ها و فرایندهای دیگر با معیارهای ارزیابی متناسب طراحی کرد.

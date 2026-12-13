# Customer Segmentation & Behavioral Analytics

**Machine Learning · Unsupervised Learning · Customer Analytics**

[Portfolio home](../README.md)

An end-to-end K-Means workflow that groups customer records by behavioral and transactional patterns. It includes preprocessing, model selection, PCA visualization, a reusable pipeline, Streamlit dashboard, FastAPI inference service, notebook, reports, and automated tests.

![Executive overview with verified cluster sizes and model metrics](../assets/customer-segmentation/executive-overview.svg)

## Verified results

- 428 sample customer records and 10 numeric model features.
- Five clusters selected with a minimum-cluster-size constraint.
- Silhouette score: **0.4168**.
- First two PCA components represent **66.85%** of dataset variance.

![Customer segments in PCA space](../assets/customer-segmentation/pca-clusters.png)
![Candidate cluster evaluation](../assets/customer-segmentation/cluster-selection.png)
![Segment sizes](../assets/customer-segmentation/segment-distribution.png)

Five clusters were selected because the seven-cluster candidate created two extremely small groups (two and three records). The selected rule chooses the best silhouette candidate for which every cluster contains at least 5% of the dataset.

**Stack:** Python, Pandas, NumPy, Scikit-learn, K-Means, PCA, StandardScaler, Streamlit, FastAPI, Jupyter, Pytest.

**Limitations:** segments are descriptive, not churn or lifetime-value predictions. Silhouette score is not a measure of business value. Production use requires business validation and outcome data.

**Demo:** public charts and case study only; no live interactive URL is currently verified.  
**Source:** private repository; not included here.

### فارسی

فرایند کامل بخش‌بندی مشتریان با K-Means روی ۴۲۸ رکورد نمونه و ۱۰ ویژگی عددی. پنج خوشه با امتیاز Silhouette برابر 0.4168 انتخاب شده‌اند و دو مؤلفه اول PCA، ۶۶.۸۵٪ واریانس داده را نمایش می‌دهند. داشبورد Streamlit، سرویس FastAPI و نوت‌بوک نیز در پروژه اصلی وجود دارند.

این خروجی توصیفی است و ادعای پیش‌بینی ریزش یا سودآوری مشتری ندارد. برای کسب‌وکارهای دیگر می‌توان نسخه‌ای متناسب با داده و شاخص‌های اختصاصی طراحی کرد.

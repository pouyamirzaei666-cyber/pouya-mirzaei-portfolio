# LinkedIn Post Drafts

Portfolio: https://github.com/pouyamirzaei666-cyber/pouya-mirzaei-portfolio

## 1. Customer Segmentation

How can raw customer data become useful business segments?

I built an end-to-end customer segmentation workflow using Python and unsupervised machine learning. It processes 428 sample customer records across 10 behavioral and transactional features, compares K-Means cluster counts, and selects a five-cluster solution using silhouette score and a minimum cluster-size constraint.

The selected solution achieved a silhouette score of 0.4168. PCA is used to visualize the groups, while clustering is performed in the full standardized feature space. The project includes a reusable pipeline, Streamlit dashboard, FastAPI service, notebook, and automated tests.

These are descriptive segments, not churn or profitability predictions. Business value needs to be validated with outcome data.

I can build similar customer-analytics workflows around a company's own data and objectives.

#MachineLearning #DataScience #CustomerAnalytics #Python

## 2. Sonora — Music Discovery

I built Sonora, a content-based music-discovery prototype. It represents tracks using nine numerical audio features, standardizes them, and retrieves nearby tracks with a nearest-neighbor search.

The project combines data cleaning, feature engineering, exploratory clustering, a Streamlit interface, and an optional FastAPI service.

Numerical feature proximity is not the same as a listener's subjective perception of musical similarity. Human evaluation is still needed before making quality or accuracy claims. Sonora is independent and is not affiliated with Spotify.

I can develop similar recommendation and similarity-search systems for product catalogues and content libraries.

#RecommendationSystems #MachineLearning #Python #FastAPI

## 3. Workout Finder ML

How do you search an exercise catalogue without forcing a classifier to rediscover metadata that already exists?

Workout Finder combines exact filters for target muscle, equipment, and experience level with optional text ranking. The text layer compares Word TF-IDF, Character TF-IDF, and a hybrid ranker weighted 65/35.

The documented offline evaluation uses 582 grouped hold-out queries. The hybrid method recorded nDCG@10 of 0.4449 using a metadata-derived relevance proxy. That proxy is not human judgement, so the result should not be read as real-world recommendation accuracy.

The project is a catalogue retrieval tool—not a medical, injury-risk, or personalized training system.

#InformationRetrieval #TFIDF #Python #FastAPI #Streamlit

## 4. Workout Calorie Estimator

I developed a regression-based workout calorie estimator using Python. The project compares regression models, analyzes prediction errors across workout types, examines feature importance, and exposes a Streamlit interface with an optional FastAPI endpoint.

The reported test metrics were MAE 30.27 calories, RMSE 40.57, and R² 0.980. The test split was viewed during model comparison and feature-importance analysis, so these figures are exploratory and may be optimistic. A new untouched holdout set is needed for a stronger final evaluation.

The model estimates recorded dataset values; it does not directly measure actual energy expenditure.

#Regression #PredictiveAnalytics #MachineLearning #Python

## 5. Noavaran — HR & Payroll

I worked on Noavaran, a Persian-first desktop application for employee records and payroll administration.

The application uses Python, Tkinter, and SQLite. Its documented capabilities include employee management, configurable gross-to-net calculations, payroll history, PDF payslips, right-to-left Excel reports, ZIP backups, and administrator password hashing.

I independently ran the supplied version 1.0.3 source tests in a review environment: 14 tests passed. The Windows executable still needs a real Windows build and acceptance test.

One important boundary: the payroll rates are configurable examples; tax is entered manually, and the app does not claim automatic compliance with current labour, tax, or insurance rules.

#Python #Tkinter #SQLite #BusinessSoftware #Payroll

## 6. Rahfaraz

A productivity application is more than a collection of screens. Calendar behavior, data persistence, responsive layout, and release quality matter just as much.

Rahfaraz is a Persian RTL productivity platform covering goals, habits, weekly planning, personal finance, and progress reports, with Android and Windows targets.

The latest repository snapshot referenced in this portfolio is **3.3.3 RC10**, committed with responsive UX and cross-platform fixes. This confirms the code snapshot, not a successful RC10 CI run, signed release, store publication, or final real-device acceptance. Those checks must be verified against RC10 before making a release claim.

#SoftwareEngineering #Android #QualityAssurance #GitHubActions

## 7. Banaava

Building management often involves scattered spreadsheets, manual charge calculations, payment records, and maintenance requests.

Banaava brings units, residents, recurring charges, payments, expenses, maintenance requests, monthly reports, CSV export, and backups into one local-first application.

The documented 0.3.5 report records 37 passing automated tests. Core data is stored locally in SQLite. SMS recipients and text are prepared in Android's messaging app for the manager to review and send. Cloud sync and automatic background SMS are not claimed features.

#BusinessSoftware #Python #SQLite #Android

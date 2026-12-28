![Arnau Guerra González · Software Developer · Applied AI, Data Engineering and Automation](assets/arnau-guerra.png)

**Girona, Spain** · [Connect with me on LinkedIn](https://www.linkedin.com/in/arnau-guerra-gonzalez/)

I've spent two years building mobile apps with **Kotlin, Jetpack Compose and Kotlin Multiplatform**. During my vocational specialization in AI and Big Data, I started building tools to automate document processing, manage inventory and help teams decide where to focus their efforts.

## Selected projects

### [EnerSight 2.0](https://github.com/Arniwar/EnerSight) · Energy analytics & explainable AI

I extended our team's final project to **40 buildings in Helsinki**. When I compared hourly readings with published daily totals, I found 1,057 cases where the hourly sum was twice the daily figure. I kept the raw readings but excluded those days from feature calculations. I also built a trilingual dashboard that uses SHAP to explain which factors influenced each hourly estimate.

**Python · XGBoost · SHAP · FastAPI · React · Docker**<br>
[View the dashboard](https://github.com/Arniwar/EnerSight/blob/main/docs/img/overview-en.png) · [Explore the project in English](https://github.com/Arniwar/EnerSight/blob/main/README.en.md) · [Read the data audit in Spanish](https://github.com/Arniwar/EnerSight/blob/main/docs/AUDITORIA_HELSINKI.md)

### [Football Analytics](https://github.com/Arniwar/football-analytics-ml) · Simulation & clustering

I simulated **4,800 matches** to test whether my analysis could detect a decline in home advantage that I built into the data. The dashboard compares two ten-season windows and shows how consistently K-Means groups fictional clubs across repeated runs.

**Python · scikit-learn · Streamlit · pytest**  
[View the dashboard](https://github.com/Arniwar/football-analytics-ml/blob/main/screenshots/dashboard.png) · [Explore clustering](https://github.com/Arniwar/football-analytics-ml/blob/main/screenshots/clustering.png) · [Read in Catalan](https://github.com/Arniwar/football-analytics-ml/blob/main/README.ca.md)

### [FarmaXarxa](https://github.com/Arniwar/pharmacy-inventory-databricks) · Data engineering

What happens if the same sales batch runs twice? I used Delta Lake to detect a repeated batch. Two sales reduced stock from **120 units to 90**. On the second run, both the balance and the table version stayed unchanged.

**Databricks · PySpark · Delta Lake · Spark SQL**  
[Open the notebook](https://github.com/Arniwar/pharmacy-inventory-databricks/blob/main/FarmaXarxa.ipynb) · [See the retry check](https://github.com/Arniwar/pharmacy-inventory-databricks/blob/main/docs/databricks-idempotency.png)

### [AI Receipt Scanner](https://github.com/Arniwar/ai-receipt-scanner) · Applied AI

I built a local app that reads Spanish and Catalan receipts and lets people review expenses before exporting them. In a five-receipt experiment, all three OCR approaches found the four complete totals. On the incomplete receipt, one service mistook a subtotal for the total. The app flagged it for review.

**Python · RapidOCR · Amazon Textract · Gradio**  
[See the interface](https://github.com/Arniwar/ai-receipt-scanner/blob/main/docs/screenshots/gradio.png) · [Read the experiment in Spanish](https://github.com/Arniwar/ai-receipt-scanner/blob/main/experimento.ipynb)

### [Customer Churn Prediction](https://github.com/Arniwar/customer-churn-prediction) · Supervised learning

I compared models for a retention team that could contact just 10% of customers. In an internal evaluation, logistic regression ranked **107 customers who left** in the top 140, compared with about 37 expected at random. Every selected customer had a monthly contract, so the ranking missed all departures on longer contracts.

**R · pandas · scikit-learn · Streamlit**  
[Explore customer segments](https://github.com/Arniwar/customer-churn-prediction/blob/main/notebooks/03_customer_segmentation.ipynb) · [Review the model comparison](https://github.com/Arniwar/customer-churn-prediction/blob/main/notebooks/04_churn_prediction.ipynb)

### [StoreWatch](https://github.com/Arniwar/store-watch) · Release monitoring & automation

As a mobile developer, I kept checking Google Play and the App Store to see when my releases went live. I built StoreWatch on my own initiative to let me know when a new version appeared while I worked on other tasks.

I refined StoreWatch for my portfolio. This version checks stable apps every six hours, then **every five minutes for an hour** after a version change to catch follow-up releases. It also prevents duplicate alerts for the same version on each device.

**TypeScript · Next.js · React · Prisma · SQLite · Web Push**<br>
[View the dashboard](https://github.com/Arniwar/store-watch/blob/main/docs/panel.png) · [Explore the monitoring tests](https://github.com/Arniwar/store-watch/blob/main/tests/monitor.test.ts)

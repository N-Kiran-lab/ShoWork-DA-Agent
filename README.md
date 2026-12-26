# ShoWork (DA Agent)

ShoWork is a DA agent with no AI: it checks the data, runs the SQL and writes the report, so readers don't need Excel, PostgreSQL or Power BI.

## What it does
- Turns a cleaned CSV file into an interactive report with filters and charts.
- Runs in a browser on a laptop or desktop computer, with nothing to install.
- Reads your file inside the browser and does not upload it.
- Warns you when the data does not match the verified data.

## Healthcare report
Synthetic patient records, not real patients.

![ShoWork healthcare report](screenshots/healthcare-report.png)

36.04% of inpatient stays (409 of 1,135) were readmissions within 30 days.

## E-commerce report
Real, anonymised orders published by Olist.

![ShoWork e-commerce report](screenshots/ecommerce-report.png)

36.49% of delivered 1-star orders were late, against 1.87% of 5-star orders. This is a link, not proof of cause.

## Built with
SQL, HTML, CSS and JavaScript, with the help of an AI assistant (Claude). No AI model runs inside the tool.

## Data
- [Hospital Patient Records, Maven Analytics](https://mavenanalytics.io/data-playground/hospital-patient-records)
- [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/olistbr/brazilian-ecommerce), CC BY-NC-SA 4.0. The e-commerce screenshot and figures are shared under the same licence.

## Rights
The ShoWork tool is © 2026 N Kiran. All rights reserved. The data belongs to its publishers.

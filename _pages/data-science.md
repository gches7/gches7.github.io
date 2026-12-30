---
layout: single
title: "Data Science"
permalink: /data-science/
author_profile: true
---

{% assign img = "/images/portfolio/" | prepend: site.baseurl %}

<div class="portfolio" markdown="1">

## Robustness of the Brazilian Domestic Air Network

<div class="portfolio-gallery">
  <figure><a href="{{ img }}air-network-articulation.png"><img src="{{ img }}air-network-articulation.png" alt="Articulation points of the Brazilian air network" loading="lazy"></a><figcaption>The 18 articulation points: the 2-connected core in the center, and the airports that lose all connection if the articulation of the same color fails</figcaption></figure>
  <figure><a href="{{ img }}air-network-graph.png"><img src="{{ img }}air-network-graph.png" alt="Graph of the Brazilian domestic air network" loading="lazy"></a><figcaption>The full network: 176 airports and 964 routes</figcaption></figure>
</div>

This project combines graph theory with real data to measure how robust the Brazilian domestic air network is and which airports pose the greatest risk of disconnection. The theoretical part proves Menger's Theorem (the equivalence between independent paths and separating sets) and derives it from the Max-Flow Min-Cut Theorem. The applied part models the 2025 network as a graph with **176 airports and 964 routes**, built from **over 1 million flight records** from ANAC's (Brazilian Civil Aviation Agency) public data.

### Key techniques applied

- Graph connectivity: computed vertex and edge connectivity, verified Whitney's inequality κ(G) ≤ λ(G) ≤ δ(G), and decomposed the network into 2-connected blocks and articulation points.
- Menger's Theorem: computed the maximum number of internally disjoint paths for all **14,436 airport pairs** without a direct flight, using max flow on an auxiliary network where each vertex is split into an in/out arc of capacity 1.
- Max-Flow Min-Cut: ran the Edmonds-Karp algorithm (O(nm²), independent of capacities) between the five largest hubs, using the number of flights per route as capacity.
- Flow decomposition: implemented the decomposition lemma from scratch (BFS and bottleneck subtraction) to turn edge flows into explicit s–t paths, since NetworkX returns only the flow on each edge.
- Failure simulation: removed each airport and counted the pairs left without any route, $$\binom{n-1}{2} - \sum_i \binom{\lvert C_i \rvert}{2}$$, where $$C_i$$ are the connected components of $$G - v$$.
- Betweenness centrality and operational metrics (cancellation rate, airline concentration, median delay).
- Performance: built the auxiliary and residual networks once and reused them across all 14,436 max-flow computations.

### Key findings

- Traffic volume and structural criticality are different things. Guarulhos and Congonhas each handle about a quarter of all flights, but their failure barely disconnects the network. Manaus handles only 3% of flights, yet its failure leaves the most airport pairs (1,194) without any route.
- The network has a robust 2-connected core and a fragile periphery: 33 airports hang on a single articulation point, and 36.1% of the pairs without a direct flight depend on a single intermediate airport.
- Inside the core there are 8 to 27 independent routes between airports, so at least eight airports would have to fail at once to cut these connections.
- Hidden bottlenecks: some airports have several routes, but all of them go through the same hub, so they have only one independent path.
- Max flow between hubs is limited by the endpoints, not by the interior of the network. Each pair's flow spreads over 66 to 306 paths, and the direct flight carries at most 16.6% of it.
- At Viracopos, 92.5% of flights belong to a single airline, a concentration risk that the topology alone does not show.

Github repository: [Brazilian Air Network Robustness](https://github.com/gches7/malha_aerea_nacional)\\
Full report: [Report (PDF)](https://github.com/gches7/malha_aerea_nacional/blob/main/relatorio.pdf)\\
*Group project. The report and repository are in Portuguese.*

---

## Strategic Cocoa Market Analysis

<div class="portfolio-media-side" markdown="1">
<figure class="portfolio-media" markdown="0"><a href="{{ img }}cocoa.png"><img src="{{ img }}cocoa.png" alt="Strategic Cocoa Market Analysis" loading="lazy"></a></figure>
<div class="portfolio-media-text" markdown="1">

A data-driven market study of Brazil's position during the 2024 cocoa price boom, when New York futures passed their 1977 record. I combined four public data sources (IBGE's monthly crop survey (LSPA), the 2017 Agricultural Census, municipal crop data and cocoa futures prices) to answer four questions. Is Brazilian production growing? Does more planted area lead to higher yields? Are there seasonal patterns? Who are the producers? The result is a 24-page report for producers and investors.

### Key techniques applied

- Data integration: IBGE tables plus futures prices pulled through an API (quantmod), cleaned and turned into monthly time series with the tidyverse.
- Hypothesis testing: Pearson correlation tests with p-values, 95% confidence intervals and Bayes factors (ggstatsplot) on 59 months of data.
- Trend modeling: linear regression (OLS) with confidence bands for production and yield.
- Time series analysis: additive decomposition, differencing and ACF/PACF, applied to both crop and price series to check whether seasonal patterns are statistically significant.
- Descriptive statistics and visualization: growth rates and coefficients of variation, shown in ggplot2/patchwork panels made for the report.

### Results

- Production grew 19.5% and yield 8.7% from 2020 to 2024, while cocoa futures prices rose, which points to a sector recovery.
- Yield shows no correlation with planted area (r = −0.08, p = 0.55). Growth comes from more land, not from higher productivity, so technology such as disease-resistant clones and crop monitoring is the main lever for Brazil.
- The yield trend turns downward in 2023, the El Niño year, as a record global supply deficit pushed prices up as much as 191% in 2024.
- Family farms make up 79% of establishments but produce about 49% of the output, and only 2.6% of establishments belong to a cooperative.

View the full report: [Strategic Cocoa Market Analysis](https://drive.google.com/file/d/1or0s4yDLC_Hnp4a_rs4mmQGiF3iHw91w/view?usp=sharing)\\
Github repository: [Cocoa Market Research](https://github.com/gches7/cocoa_market_research.git)\\
Statistical analysis, R code and writing by me; report design by João Fenuchi. Report and repository in Portuguese.

</div>
</div>

---

## Sales Dashboard and Demand Planning

<div class="portfolio-gallery">
  <figure><a href="{{ img }}sales-dashboard.png"><img src="{{ img }}sales-dashboard.png" alt="Sales dashboard overview with key indicators and monthly revenue" loading="lazy"></a><figcaption>Overview: key indicators and monthly revenue</figcaption></figure>
  <figure><a href="{{ img }}sales-map.png"><img src="{{ img }}sales-map.png" alt="Map and ranking of orders by Brazilian region" loading="lazy"></a><figcaption>Where demand comes from: orders by region</figcaption></figure>
  <figure><a href="{{ img }}sales-weekday.png"><img src="{{ img }}sales-weekday.png" alt="Average daily revenue by day of the week" loading="lazy"></a><figcaption>Average daily revenue by weekday (BRL thousand): Sunday is 42% below Wednesday</figcaption></figure>
  <figure><a href="{{ img }}sales-forecast.png"><img src="{{ img }}sales-forecast.png" alt="Monthly revenue history and two-month forecast" loading="lazy"></a><figcaption>Two-month revenue forecast, with the typical error range</figcaption></figure>
</div>

When does demand rise and fall, where does it come from, and what should the business expect next? This project turns 18 months of sales records (**85,000 orders** across five regions and three sales channels) into answers that support decisions on inventory, delivery capacity and budget. Leaders get a one-page summary and a live dashboard they can explore on their own. Technical readers get the code and the tests behind the forecast.

### Key findings

- **Weekends need a different plan.** Sunday revenue is 42% lower than Wednesday's. Customers place fewer orders, but spend about the same on each one.
- **One staffing rule can fit every region.** The Southeast gets about seven times more orders than the North, yet demand follows almost the same weekly pattern everywhere.
- **Revenue depends on a few sources.** The app brings in 55% of sales, and electronics generate 61% of revenue from only 14% of orders.
- **The business is growing, with clear peaks.** Revenue in the first half of 2026 was 23% higher than a year earlier. It peaked in November and December and was lowest in February.

### Key techniques applied

- Interactive dashboard: a Streamlit and Plotly app with four views (overview, geography, products and channels, seasonality and planning), shared filters and CSV upload.
- Demand forecasting: a two-month projection of revenue, orders and items using a weighted moving average.
- Forecast validation: rolling-origin backtesting, where each prediction uses only the data available at that point. The average revenue error was 11.9% one month ahead, against 14.2% for the historical average. Two months ahead, the two methods performed about the same, so the forecast is a planning reference, not a guarantee.
- Data quality: automated checks for missing values, duplicates and invalid records, reported inside the app.
- Executive communication: insights, automation proposals and recommendations condensed into a single page.

Live dashboard: [Sales Dashboard](https://dash-vendas-n8nsuahpvbzecdfdhgjndr.streamlit.app/)\\
One-page summary: [Executive one-pager (PDF)](https://github.com/gches7/sales_demand_dashboard/blob/main/onepager_vendas.pdf)\\
Github repository: [Sales Demand Dashboard](https://github.com/gches7/sales_demand_dashboard)\\
*Based on a technical case with fictional data. The dashboard, one-pager and repository are in Portuguese.*

---

## Marketing Funnel Optimizer

<div class="portfolio-media-side" markdown="1">
<figure class="portfolio-media" markdown="0"><a href="{{ img }}funnel.jpg"><img src="{{ img }}funnel.jpg" alt="Marketing Funnel Optimizer" loading="lazy"></a></figure>
<div class="portfolio-media-text" markdown="1">

Project developed to optimize the marketing funnel of a financial consultant launching digital products. The funnel consisted of three main steps, each correlated with the others. The goal was to simulate risks during the product launch process, obtain optimized parameters for budget allocation, and analyze the sensitivity of the strategy to specific parameters.

### Key techniques applied

- Operations research: Implementation of the funnel as a linear program, finding optimal solutions for budget allocation, profit and cost functions.
- User interface: Built an easy-to-use UI with Streamlit, enabling the client to interact with the model, simulate scenarios, and adapt the strategy in real time.
- Parameterized simulation: Development of a flexible simulation model to explore different parameter configurations.
- Simulated taxes and conversion metrics.

### Results

- Delivered an in-depth view and simulation of the complete marketing funnel, providing a preview of profits at each step and across the entire funnel.
- Achieved optimized budget allocation.
- Provided insights into strategy adaptation and goals for the ad campaign, focusing on maximizing conversions while minimizing budget.

Github repository: [Marketing funnel optimizer](https://github.com/gches7/funnel_optimizer.git)

</div>
</div>

---

## Organizational Culture Diagnosis Automation

<div class="portfolio-gallery single">
  <figure><a href="{{ img }}culture.png"><img src="{{ img }}culture.png" alt="Organizational Culture Diagnosis Automation" loading="lazy"></a></figure>
</div>

A web app built for an HR consulting firm to automate the reporting of its organizational culture survey, based on Richard Barrett's methodology. Consultants upload the raw survey export, and the app turns hundreds of Likert-scale answers into the charts used in the client's culture diagnosis. These show the strengths and weak points of the culture and work environment of each business unit.

### Key techniques applied

- ETL: reads the raw Excel export with openpyxl and pandas, cleans it, splits responses by business unit and arranges the 47 questions into 16 thematic groups.
- Scoring: totals answers and percentages for each question, group and unit, and computes a 0–10 favorability score (share of "agree" and "strongly agree") to rank the groups.
- Data visualization: matplotlib charts (answer breakdown per question group, group totals, score rankings) redesigned from the firm's previous report to fit the client's needs.
- Report automation: exports the charts for one unit or all units to PDF and merges them into one report with pypdf, ready to download or send by email.
- Web app: a Streamlit interface with user login and a filter by business unit.

### Results

- Cut report production from about 8 hours of manual work to about 3 minutes.
- Cleaner, more consistent charts than the previous version of the report.
- A browser-based tool consultants can use on any device, with nothing to install.

---

## Winner horses prediction

<div class="portfolio-gallery">
  <figure><a href="{{ img }}horses-roc.png"><img src="{{ img }}horses-roc.png" alt="ROC/AUC Analysis" loading="lazy"></a><figcaption>ROC/AUC Analysis</figcaption></figure>
  <figure><a href="{{ img }}horses-features.png"><img src="{{ img }}horses-features.png" alt="Feature importance analysis" loading="lazy"></a><figcaption>Feature importance analysis</figcaption></figure>
  <figure><a href="{{ img }}horses-ui.jpg"><img src="{{ img }}horses-ui.jpg" alt="Streamlit UI" loading="lazy"></a><figcaption>Streamlit UI</figcaption></figure>
</div>

Sample project to showcase to a horse breeder the use of machine learning techniques to predict race winner horses based on external factors.

### Key techniques applied

- Machine learning models: SVM Classifier, Logistic Regression, Random Forest Classifier/Regressor, KNN Classifier
- Model selection: Analyzed several model evaluation metrics to find the model that best fit the client's criteria for feature importance, as well as accuracy and predictive performance.
- Normality test: Conducted Shapiro-Wilk's normality test to evaluate the need to apply scaling on numerical features.
- User interface: Built an easy-to-use UI, enabling the client to interact with the model.

### Results

- Model with good predictive performance and best feature importance selection based on the client's needs.

Github repository: [Winner horses prediction](https://github.com/gches7/winner_horses.git)

---

## Market Analysis of Consortia in Brazil

<div class="portfolio-gallery">
  <figure><a href="{{ img }}consortia-1.png"><img src="{{ img }}consortia-1.png" alt="Market Analysis of Consortia in Brazil" loading="lazy"></a></figure>
  <figure><a href="{{ img }}consortia-2.png"><img src="{{ img }}consortia-2.png" alt="Market Analysis of Consortia in Brazil" loading="lazy"></a></figure>
  <figure><a href="{{ img }}consortia-3.png"><img src="{{ img }}consortia-3.png" alt="Market Analysis of Consortia in Brazil" loading="lazy"></a></figure>
</div>

This project presents a comprehensive analysis of the consortia market in Brazil based on public data from IBGE and Central Bank of Brazil, highlighting the main administrators, the most financed goods, and market trends. The study utilizes data analysis and Business Intelligence (BI) techniques to identify key industry patterns and provide actionable insights.

### Key techniques applied

- Exploratory Data Analysis (EDA): Identification of trends in consortia participation and administrator performance.
- Time Series Analysis: Evaluation of +61% growth in consortia adoption (2020-2024) due to macroeconomic factors.
- Market Segmentation: Classification of the most popular financed goods and regional market trends.
- Linear Regression: Identify data behavior throughout time.

View the full document: [Market Analysis of Consortia in Brazil](https://drive.google.com/file/d/1VG4uTklaXDe9uhPHK2cVNHoW-EkwR-SI/view?usp=sharing)\\
Github repository: [Consortia in Brazil](https://github.com/gches7/consortia_brazil.git)\\
*Available temporarily only in Portuguese (translation in progress).*

</div>

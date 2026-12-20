![Traffic Light Credit Decisions](assets/cover.png)

# Traffic Light Credit Decisions

A default-risk model that sorts personal loan applications into green, yellow or red, so a bank can decide more of them automatically without taking on more risk.

Live demo: [interactive simulator](https://alexkyoya.github.io/traffic-light-credit/app/) (in French) · Portfolio: [alexkyoya.github.io](https://alexkyoya.github.io)

## The problem
Every application an analyst reviews costs time. The question is how many can be decided automatically, approving the safest and declining the riskiest, while keeping the approved group low-risk.

## What I built
1. A probability of default (PD) model on 133,503 Lending Club personal loans (36-month loans, 2010-2013).
2. A decision rule: green (lowest 40% of risk on the training data) is approved automatically, yellow goes to analyst review, red (highest 10%) is declined automatically.
3. Reason codes: the top three contributions to each client's risk explain every yellow or red decision.
4. An online simulator: enter a client's details to get a PD and a decision, or move the thresholds and see the trade-offs.

## Results (out-of-time test set, 80,366 loans)
- Automated decisions (green + red): 46.3% of applications are decided without an analyst.
- Automatic approval (green): 35.7% of applications, with a default rate of 7.5% vs. 12.2% on average.
- Analyst review (yellow): 53.7% of applications, default rate 13.7%.
- Automatic decline (red): 10.6% of applications, default rate 20.4%. It stops 17.8% of all defaults, at the cost of declining 9.6% of good clients.
- Retained model: logistic regression, test AUC 0.618.
- Calibration: mean predicted PD 12.8% vs. 12.2% observed, close in every risk decile.

## How I validated it
1. Out-of-time split: trained on 2010-2012 (53,137 loans), tested on 2013 (80,366 loans).
2. Found a selection bias: recent loans only appear if they ended early, which inflated the 2014 default rate to 18.9%. Excluded 2014+ and 60-month loans.
3. Left out Lending Club's own grade and interest rate, which are outputs of the platform's risk model.
4. Champion vs. challenger: LightGBM gained only +0.007 AUC, below the +0.01 bar, so the transparent model was kept.

## Tech stack
Python · pandas · NumPy · scikit-learn · LightGBM · Matplotlib · JavaScript (simulator)

## Repo structure
- `notebook/01_data.ipynb`: full analysis, with notes in French
- `app/`: the simulator (`index.html`, `scoring.js`, `modele.json`, `simulateur.csv`) and `build_simulator.py`, which builds it from the model

## How to run
1. Download `lending_club_loan_two.csv` and `lending_club_info.csv` from Kaggle into `data/`.
2. `python -m venv .venv`, activate it, then `pip install pandas numpy scikit-learn lightgbm matplotlib pyarrow jupyter`.
3. Open `notebook/01_data.ipynb` and run all cells.

## Key takeaways
1. Checking how the data was collected mattered more than model choice: the 2014 jump was missing data, not risk.
2. A small AUC gain is not worth losing explainability in a credit decision.
3. Limits: approved loans only (no reject inference), U.S. data, no credit bureau score, and a simplified loss estimate in the simulator.

---
Author: Alex Zhao · McGill MMA · [LinkedIn](https://linkedin.com/in/alex-zhao-7b45a8222) · [Portfolio](https://alexkyoya.github.io)

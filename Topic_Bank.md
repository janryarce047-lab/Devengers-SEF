# Devengers Research Topic Bank

**CCSFEN1L Software Engineering | BSCS241A | 2nd Term, A.Y. 2026–2027**

**Adviser:** Mr. Justin Macam  
**Source laboratory:** Lab 01

## Ranking Summary

| Rank | Topic | Primary paradigm | Interest | Feasibility | Total |
| --- | --- | --- | ---: | ---: | ---: |
| 1 | AidTrack | AI Agents and Responsible AI | 5/5 | 4/5 | 9/10 |
| 2 | HireSafe PH | Machine Learning | 4/5 | 3/5 | 7/10 |
| 3 | Portion | Machine Learning | 4/5 | 3/5 | 7/10 |

## Rank 1. AidTrack

**AidTrack: A Human-Guided AI Agent for Dynamic Disaster Relief Donation Matching Under Uncertain Pledge Fulfillment**

We will test whether an agent that updates donation matches as pledges change can reduce unmet priority demand compared with deterministic matching. Relief coordinators will review the recommendations.

- **Data:** Generate 300 reproducible scenarios with requests, priorities, deadlines, and pledge fulfillment events.
- **Compute:** Run both methods on identical events using Python and OR-Tools on a laptop.
- **Metrics:** Unmet priority demand, allocation revisions, and constraint violations.
- **Risk:** Unrealistic pledge assumptions could distort the results. We will test several fulfillment conditions and seek coordinator feedback.

## Rank 2. HireSafe PH

**HireSafe PH: An Uncertainty-Aware Machine Learning Approach for Screening Potentially Fraudulent Online Recruitment Advertisements in the Philippines**

We will test whether referring uncertain job ads for further review reduces false warnings while maintaining useful screening coverage.

- **Data:** Check reuse terms for the 17,880 EMSCAD ads. Seek 200 independently verified Philippine ads covering both legitimate and fraudulent postings. Remove personal details and reserve the local ads for testing.
- **Compute:** Use TF-IDF, logistic regression, and a calibrated support vector machine on a laptop or Google Colab CPU. Set deferral thresholds on validation data.
- **Metrics:** Precision, recall, false-positive rate, and the trade-off between prediction error and coverage.
- **Risk:** Reliable local labels may be scarce. We will check data access early and exclude disputed labels.

## Rank 3. Portion

**Portion: Machine Learning-Based Demand Forecasting and Adaptive Batch Preparation Optimization for University Cafeterias**

We will test whether adjusting meal batches during the day reduces unsold portions without increasing unmet demand compared with fixed daily preparation.

- **Data:** Request written permission to use 60 operating days of preparation records, time-stamped sales, leftovers, stockouts, and schedules for selected meals. Exclude customer identifiers.
- **Compute:** Compare historical averages with random forest forecasts on a laptop. Test on later dates and simulate batch decisions under cooking constraints.
- **Metrics:** Forecasting error, unsold portions, and unmet meal demand.
- **Risk:** Sales can understate demand when meals sell out. We will record stockout times and observable unmet requests.

## Ranking Rationale

AidTrack builds on our existing application and lets us test donation matching through simulations with human oversight. HireSafe PH scored higher in the preliminary Lab 01 assessment, but AidTrack depends less on external data. We would switch to HireSafe PH if we cannot establish credible simulation assumptions and can obtain verified recruitment ads.

## Team Contributions

| Member | Role | Contribution |
| --- | --- | --- |
| Arce, Janry M. | Project Lead / Scrum Master | Refined and documented the proposals. |
| Tadia, Beneath | Research Lead | Helped identify and refine research topics. |
| Custodio, Crisbel | Technical Lead | Helped identify and refine research topics. |

## Submission Documents

- [Topic Bank PDF with references](docs/BSCS241A___Devengers_Topic_Bank%201.pdf)
- [LaTeX source](docs/bscs241a-devengers-topicbank.tex)

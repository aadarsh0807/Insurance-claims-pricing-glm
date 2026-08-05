# Insurance Claims Pricing with GLMs

*Aadarsh Sinnathambi | Financial Mathematics, University College Cork*

## Business problem

Insurance companies can't charge every driver the same price. Risk varies a lot between drivers, cars, and locations. If everyone pays the same flat premium, low-risk drivers end up overpaying and eventually leave for a cheaper insurer, while high-risk drivers are underpriced and stay. Over time this makes the insurer's book of business more expensive to cover — a problem known as adverse selection.

The standard fix is to price each policy based on its own risk. Actuaries do this by splitting the problem into two parts:

- How often will this driver claim? (frequency)
- If they do claim, how much will it cost? (severity)

Multiplying these two together gives a fair, risk-based price for each policy — before the insurer adds profit margin and running costs on top.

## Data

This project uses the French Motor Claims dataset (freMTPL2), a well-known public dataset used in actuarial research, sourced via Kaggle:
- https://www.kaggle.com/datasets/floser/french-motor-claims-datasets-fremtpl2freq
- https://www.kaggle.com/datasets/floser/fremtpl2sev

It covers around 678,000 policies, with details like driver age, vehicle age and power, no-claims bonus score, whether the area is rural or urban, and the region and brand of the car.

Before modelling, the data needed some cleaning, following standard practice for this dataset:
- Exposure (the fraction of the year a policy was active) was capped at 1.0 — a small number of records showed more than a full year.
- Claim counts were capped at 4 — a few policies reported implausibly high numbers.
- A small number of claims that couldn't be matched to any policy were removed.

## Approach

**Frequency model.** I used a Poisson regression, the standard model for count data like "number of claims". Claim counts are always whole numbers, often zero, and don't follow a normal bell-curve distribution — a Poisson model handles this properly where an ordinary linear regression wouldn't. Each policy's time on risk (exposure) was accounted for using sample weights.

**Severity model.** I used a Gamma regression, the standard model for cost data that's always positive and skewed — most claims are small, but a few are very large. This model was only fit on the policies that actually had at least one claim.

**Fitting notes.** Both models needed feature scaling before they would fit properly — without it, the optimizer broke down and every coefficient came out as zero. This happens because the rating factors sit on very different scales (e.g. density in the thousands vs. 0/1 dummy variables). I also had to tune how much regularization — a technique that prevents overfitting — each model needed. The severity model needed much stronger regularization, since it was trained on a smaller and noisier set of claims (around 21,000, versus 678,000 policies for frequency).

**Pure premium.** Multiplying the predicted frequency and predicted severity gives a fair price for each policy. I compared this against a flat rate (the same price for everyone) to see how differently the two approaches price risk across the portfolio.

## Evaluation

I checked the models two different ways, because they answer two different questions.

**Deviance explained** is the GLM equivalent of R² — it measures how much of the variation in claims the model explains. It came out fairly low for both models (about 3% for frequency, 0.4% for severity). That isn't a mistake — individual claims are genuinely hard to predict, and this result matches published research on this exact dataset.

**Gini coefficient** measures something different: how well the model ranks risk from lowest to highest. This is the number actuaries actually care about most, since a pricing model doesn't need to predict every claim perfectly — it just needs to correctly identify which policies are riskier than others. The model scored a **Gini of 0.347**, showing it separates low-risk and high-risk policies well, even though it can't predict any single claim precisely.

## Limitations and assumptions

No model is perfect, and it's worth being upfront about where this one has limits:

- Frequency and severity were modelled separately, and assumed to be unrelated. In reality, a riskier driver profile might also be linked to more expensive claims — this project doesn't test for that.
- The models don't include interactions between rating factors. Each factor's effect is assumed to be the same regardless of the others — e.g. the no-claims bonus effect is assumed identical in rural and urban areas, which may not be true.
- Capping claim counts and exposure was a standard cleaning choice, not something derived from the data — a handful of genuinely high-claim policies get treated the same as an average one.
- Claims that couldn't be matched to a policy were removed rather than investigated, so it isn't fully clear why the mismatch happened.
- The model was tested on a random sample of policies, not on future data. A real pricing model would need to be checked against how claims trends change over time.
- This is a technical price only — it doesn't include the insurer's expenses, profit margin, or other business costs that would be added before quoting a real customer.

## Repository contents

```
Insurance_claims_pricing_glm.ipynb   # full analysis: cleaning, both GLMs, evaluation, pure premium, Gini/Lorenz
data/claims_clean.csv                # cleaned severity data (small enough to version)
.gitignore                           # excludes large raw data files
```

The raw datasets and the larger cleaned policy file aren't included in this repo — they're too large for version control. Download them from the Kaggle links above to reproduce the full pipeline.

## Tools

Python, pandas, scikit-learn, matplotlib, Jupyter.

## Author

Aadarsh Sinnathambi — Financial Mathematics student, University College Cork.

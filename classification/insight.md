## Key Insight

In this dataset, the churn rate is 42.7%, a mild class imbalance. Retained customers are dominate among those making 0 to 2 support calls, becomes relatively more common at around 3 calls, 
which may signal unresolved problems. Contract type has the strongest influence on the model's predictions (44.8% of the total absolute coefficient size among the top 10 terms): 
month-to-month contracts raise predicted churn risk, while two-year contracts lower it. It is followed by internet service (16.7%), where fiber optic raises risk and DSL lowers it. 
Longer tenure lowers risk (11.9%), while more support calls (9.6%) and senior citizen status (9.0%) raise it. 
Monthly charges account for 3.9%, and a missing-gender indicator for 4.1%. Month-to-month customers with short tenure are a priority group.

Logistic regression was chosen because it led the compared models on all four cross-validation metrics. The more complex models did not beat it, which suggests a simple additive 
relationship captures much of the available signal. It is also easier to explain: its coefficients show whether a feature raises or lowers predicted risk, with other features held constant. 
For the business, the model turns customer data into a risk score that supports targeted retention. At a threshold of 0.45, it found about 80% of churners in the test set, and 64% of the customers 
it flagged did churn. This favors catching churners, at the cost of some unnecessary contacts.

## Recommendations
 
1. **Prioritize month-to-month customers with short tenure** for retention outreach.
2. **Test offers that move them to longer contracts**, using a control group.
3. **Follow up on repeated support calls** to resolve problems early.
4. **Check outreach capacity and cost**, since about 53% of customers are flagged.
 
## Limitations
 
- The data is synthetic, and these associations do not show causation.
- Support calls must be measured before the prediction date to be valid as a predictor.
- The 0.45 threshold assumes that missing a churner costs more than an unnecessary contact.

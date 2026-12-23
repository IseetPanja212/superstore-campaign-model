# Who will say yes to the gold membership?

A superstore wants to phone its customers with an offer: a $499 membership that takes 20% off every purchase. Calls cost money, so this notebook predicts which customers are likely to say yes. It compares 13 model setups on 2,240 customers.

## Results

Tested on 440 customers the models hadn't seen. 67 of them said yes.

| Model | Accuracy | Buyers found | Right when it says yes |
| --- | ---: | ---: | ---: |
| Voting | 89.3% | 23 of 67 | 88% |
| **Stacking** | 89.1% | **27 of 67** | 77% |
| Gradient boosting | 88.6% | **27 of 67** | 73% |
| Random forest | 88.0% | 18 of 67 | 82% |
| Logistic regression | 87.7% | 21 of 67 | 72% |
| *Always guess no* | *84.8%* | *0 of 67* | |

![Stacking results: 365 correct no, 27 correct yes, 40 missed, 8 false alarms](images/stacking-confusion-matrix.png)

**Stacking is the one I'd use.** It suggests 35 calls and 27 of them reach a buyer. Calling 35 people at random would reach about 5.

**Accuracy is a poor score here.** Most customers say no, so a model that always guesses no is already 84.8% accurate. Even the best model misses 40 of the 67 buyers.

## How it works

1. **Clean:** remove missing incomes, impossible ages and extreme values.
2. **Build features:** total spent, total purchases, age and number of children.
3. **Remove overlap:** drop one of each pair of columns that say nearly the same thing.
4. **Train:** seven kinds of model, then four that combine others (AdaBoost, gradient boosting, stacking and voting).
5. **Compare** all of them on the same test customers.

## What I'd do next

- Lower the cut-off for a yes, so the model finds more buyers at the cost of a few extra calls.
- Pick the cut-off from the cost of a call and the value of a membership.
- Rename `DaysSincePurchase` in the notebook. It counts days since the customer joined.

## Run it

```
pip install -r requirements.txt
jupyter notebook superstore_campaign_model.ipynb
```

The first cell downloads the data. The random forest inside the voting model has no fixed seed, so its numbers change slightly each run.

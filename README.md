<p align="center"><img src="images/header.png" alt="" width="100%"></p>

# Invoice account classification

Suggests the accounting account for each supplier invoice item and decides **which ones can be posted automatically and which need a person**.

![Share of items posted automatically and sent to review](images/automation.png)

## Result

| Test group | Items | Simple rule | Model | Posted automatically | Wrong items posted |
|---|---|---|---|---|---|
| Original test | 51 | 90% | **98%** | 33% | 0 |
| Known item, new wording | 465 | 93% | **99.6%** | 61% | 0 |
| New item | 465 | 77% | **86%** | 34% | 0 |
| New supplier | 468 | 7% | **93%** | 1.5% | 0 |

- **The model beats the simple rule in all groups**, especially with new suppliers. The rule is "use the account this supplier and item had before".
- **Doubt goes to a person.** All 100 mistakes had low confidence and would be caught in review.
- **The price of this caution:** about two thirds of the items still need a person, including almost all from new suppliers.

The last three groups are synthetic. They show whether the model learned the rules behind the data, not how it would perform in a real company.

## How it works

1. **Data:** 343 original items are extended to 5,000 with rows created from a spreadsheet of accounting rules.
2. **Text:** pieces of words (TF-IDF with characters) handle abbreviations and typos better than whole words.
3. **Model:** logistic regression, simple to explain and with a probability for each account.
4. **Company policy:** the model recognizes a tool, and the limit of R$ 1,300 per unit decides between fixed asset and expense.
5. **Confidence cut-off:** chosen only with training data, aiming at 97% accuracy for what is posted.

See the [pipeline diagram](docs/pipeline_flowchart.md).

## Project structure

```text
├── data/
│   ├── raw/                          original files, never changed
│   ├── rules/                        accounting rules used to create new rows
│   └── processed/                    files created by notebook 01
├── notebooks/
│   ├── 01_generate_data.ipynb        creates the synthetic invoices
│   ├── 02_classify_invoices.ipynb    baseline, model, review cut-off and mistakes
│   └── archive/                      first version of the project
├── docs/
│   └── pipeline_flowchart.md         pipeline diagram
├── images/                           charts created by notebook 02
├── requirements.txt
└── LICENSE
```

## Run it

```bash
git clone https://github.com/yuhmoreira/Invoices-Account-Classification.git
cd Invoices-Account-Classification
pip install -r requirements.txt
jupyter notebook
```

Run notebook 01 and then notebook 02. All the data is in the repository.

To test other rules, edit `data/rules/generation_rules.xlsx` and run both again.

The original dataset is also [on Kaggle](https://www.kaggle.com/datasets/moreirarogerson/accounting-classification-suppliers-purchases/).

## Limitations

- All invoices are simulated. The original test has only 51 items, which had been examined in the first version.
- The data and the policy step use the same R$ 1,300 limit, which favors the tool rule.
- The tax credit is not used, because in practice it is defined together with the account and could give the answer away.
- The next step is a test on real, anonymized invoices.

---

Made by [Rogerson Moreira](https://github.com/yuhmoreira). MIT License.

# Cloud for AI: AWS Infrastructure Project (Individual Remediation)

This is an **individual** version of the Cloud for AI project, for students who need to retake this component.
Instead of the three group assignments, you will implement, test, and document **one single part** that combines
techniques from across the original three parts. Since only you can access your own AWS account,
**documentation quality** and **proof screenshots** remain essential for grading.

---

## Overview

- Document your process in a `solution-part4.md` file.
- Add screenshots or used commands with:

```
aws s3 ....
```

Record output of your commands or actions:
![screenshot output comando](/images/cli-screenshot.png)

All evidence must be embedded as **screenshots** in your documentation.

| Topic | Description |
|------|--------------|
| Documentation | Every configuration step must be documented with screenshots |
| AWS CLI | Include both commands **and** output screenshots |
| AWS Console | Include screenshots of all the forms/configs you filled in |
| Goal | Build a **serverless and scalable** ML pipeline using AWS services |

---

## Part 4 - Presigned Upload + Prediction + Scheduled Drift Detection

### Main Goal

Build a small pipeline that lets an estate agency upload a new daily batch of housing listings, get a
price prediction back for every uploaded listing, and automatically check whether the new batch "looks
like" the data the model was trained on:

1. The agency requests a **presigned S3 URL** and uploads a CSV of new listings (technique from the
   original Part 3).
2. An **EventBridge scheduled rule firing once every day at midnight** (cron expression
   `cron(0 0 * * ? *)`, i.e. `00:00` daily) starts a **Step Functions** workflow (technique from the
   original Part 2). Use the schedule, not an S3 event trigger, so the drift check always compares one
   full day's worth of uploads at a time.
3. The first state of the workflow **must produce a prediction for every listing uploaded that day** (a
   **batch transform** job, or a Lambda that invokes a real-time SageMaker endpoint row-by-row), predicting
   `median_house_value`. This step is required: a batch with no corresponding predictions does not satisfy
   the assignment. Predictions are **not** returned synchronously in the upload response; see "Where
   predictions go" below for what is required instead.
4. A **drift detection Lambda** step then compares the distribution of key numerical fields in that day's
   batch (e.g. `median_income`, `housing_median_age`, `population`) against the original training baseline.
5. If drift exceeds a threshold, the workflow logs a warning to CloudWatch and (see bonus) sends an alert.

### Data

Use the **California Housing** dataset as your training baseline: ~20,640 rows, 9 numeric columns
(`longitude`, `latitude`, `housing_median_age`, `total_rooms`, `total_bedrooms`, `population`, `households`,
`median_income`, `median_house_value`) plus one categorical column (`ocean_proximity`; you may drop it or
encode it, it is not required for the drift check). This dataset is large enough to support the three-way
split below with statistically meaningful batch sizes. A smaller dataset of a few hundred rows would not
leave enough rows per simulated day to compute a reliable drift signal.

- Dataset background: https://www.kaggle.com/datasets/camnugent/california-housing-prices
- Direct CSV download (no login required, use this for `aws s3 cp` / `curl`):
  https://raw.githubusercontent.com/ageron/handson-ml2/master/datasets/housing/housing.csv

**Required data split:**

| Split | Proportion | Approx. rows | Purpose |
|---|---|---|---|
| Training baseline | 80% | ~16,500 | Train the model **and** compute the baseline statistics (mean/std per numeric column) that the drift detector compares against. |
| Test set | 10% | ~2,065 | Held out to report your model's own accuracy/error. Not used for drift. |
| Future upload pool | 10% | ~2,065 | Never seen in training. Split further into **7 equal "daily" chunks** (~295 rows each) to simulate one week of uploads. |

**Required perturbation recipe** (apply it to the 7 daily chunks from the future upload pool, before
uploading each one on its simulated "day"):

- **Days 1-3 (control, no perturbation):** upload the chunk exactly as sampled. These days must **not**
  trigger a drift alert. This proves the detector does not raise false alarms on normal data.
- **Days 4-7 (perturbed):** before uploading, apply this fixed transformation to every row in the chunk:
  - `median_income = median_income * 1.5`
  - `housing_median_age = housing_median_age + N(0, 2 * std_dev_of_housing_median_age)` (add Gaussian noise
    with mean 0 and standard deviation equal to twice the column's original std. dev.)
  - Leave all other columns unchanged.
  - These days must trigger a drift alert on at least the `median_income` column.
- Document, with CloudWatch screenshots, that days 1-3 stayed silent and days 4-7 triggered the alert. This
  pass/fail behavior is what's graded, not the specific drift-detection statistic you choose to use (e.g.
  simple mean/std threshold, or a KS-test).

### Where predictions go

- Predictions are **not** handed back directly in the presigned-upload response. The pipeline runs
  asynchronously on a schedule, not as a synchronous request/response.
- Store one prediction record per uploaded listing in **DynamoDB** (or as a results file on S3), including
  at minimum: listing id / row index, upload day, predicted `median_house_value`, and a timestamp.
- Expose a way to **retrieve** predictions after they're generated, for example a second API Gateway
  endpoint backed by a Lambda that queries DynamoDB by day. Document the retrieval step explicitly, with
  proof (CLI/console screenshot) of reading the stored results back from S3/DynamoDB.

### Deliverables

- Presigned URL generator Lambda + proof of a successful upload.
- EventBridge schedule screenshot showing the `cron(0 0 * * ? *)` (midnight, daily) rule.
- Step Functions definition and a screenshot of a successful execution graph.
- Prediction output for every uploaded listing, stored on S3 or DynamoDB, plus proof of retrieving those
  predictions back out (see "Where predictions go" above).
- Drift detection Lambda code + CloudWatch logs showing the drift computation and result for both an
  unperturbed (days 1-3) and a perturbed (days 4-7) run.
- An AWS architecture diagram visualizing your setup (draw.io, Lucidchart, or similar).

### Bonus

- Use a **Parallel** Step Functions state to check drift on multiple columns at once (e.g. `median_income`,
  `housing_median_age`, `population` independently).
- Use **SNS** to email a notification when drift is detected (e.g., "Drift detected in today's listings
  batch").

---

### Recommendations

- Use **serverless and scalable components** wherever possible (Lambda, S3, EventBridge, Step Functions).
- Clean up all resources after testing to avoid costs.
- Clearly separate your code, screenshots, and documentation.

# AWS SageMaker XGBoost Training Lab

![AWS](https://img.shields.io/badge/Cloud-AWS-orange?logo=amazonaws)
![Service](https://img.shields.io/badge/Service-Amazon%20SageMaker-purple)
![Algorithm](https://img.shields.io/badge/Algorithm-XGBoost-green)
![Project](https://img.shields.io/badge/Project-Hands--On%20Lab-success)

## 1. Project Overview

This project documents an AWS hands-on lab for preparing biomedical data and training a binary classification model with Amazon SageMaker and XGBoost.

The dataset contains six biomechanical features describing the shape and orientation of the pelvis and lumbar spine. The model predicts whether a patient is in the **Normal** or **Abnormal** category.

The lab also demonstrates how to:

- Import and explore a public machine-learning dataset.
- Split data into training, validation, and test subsets.
- Upload datasets to Amazon S3.
- Configure an XGBoost container and SageMaker training estimator.
- Train a model using a SageMaker managed training instance.
- Review the data-preparation and training workflow.

## 2. Objectives

- Load the Vertebral Column dataset into a SageMaker notebook.
- Explore the dataset structure and target classes.
- Move the target column to the first position required by XGBoost.
- Split the dataset into representative training, validation, and test sets.
- Upload CSV files to Amazon S3.
- Train an XGBoost binary-classification model.
- Use validation data during the managed SageMaker training job.

## 3. AWS Services and Tools

| Service or Tool | Purpose |
|---|---|
| Amazon SageMaker | Managed machine-learning development and training |
| SageMaker Notebook | Interactive Python and Jupyter workflow |
| SageMaker Training | Managed model-training job |
| Amazon S3 | Storage for training, validation, and test datasets |
| Amazon EC2 | Compute backing the managed training job |
| XGBoost | Gradient-boosted tree classification algorithm |
| Python | Data processing and AWS SDK operations |
| pandas | Dataset manipulation |
| scikit-learn | Stratified train/test splitting |
| AWS SDK for Python (boto3) | AWS service operations |

## 4. Dataset

The lab uses the two-class Vertebral Column dataset from the UCI Machine Learning Repository.

| Attribute | Description |
|---|---|
| Pelvic incidence | Pelvic angle measurement |
| Pelvic tilt | Pelvic tilt measurement |
| Lumbar lordosis angle | Lumbar spine angle |
| Sacral slope | Sacral angle measurement |
| Pelvic radius | Pelvic radius measurement |
| Grade of spondylolisthesis | Degree of vertebral displacement |
| `class` | `0` for Normal and `1` for Abnormal |

The original three-class categories are converted to a binary classification target:

- **Normal:** 100 observations
- **Abnormal:** 210 observations

## 5. Data and Training Architecture

```text
UCI Vertebral Column Dataset
             |
             v
      SageMaker Notebook
             |
             +--> Explore data
             |
             +--> Move target to first column
             |
             +--> Stratified split
             |        |
             |        +--> Training: 80%
             |        +--> Test and validation pool: 20%
             |                 |
             |                 +--> Test: 10%
             |                 +--> Validation: 10%
             |
             v
      Amazon S3 CSV objects
             |
             v
   SageMaker XGBoost Training Job
             |
             +--> Training channel
             +--> Validation channel
             |
             v
       Trained model artifact
             |
             v
        S3 output location
```

## 6. Lab Procedure

### Step 1: Open the SageMaker notebook

I opened Amazon SageMaker, accessed the lab notebook environment, and opened the student notebook.

![Opening the SageMaker notebook](screenshot/opening-notebook.png)

![Accessing the notebook](screenshot/accesinng-notebook.png)

### Step 2: Import the dataset

The notebook downloaded the Vertebral Column ZIP archive and loaded the `column_2C_weka.arff` file into a pandas DataFrame.

The class values were converted to numeric labels:

- `Abnormal` = `1`
- `Normal` = `0`

![Importing the data](screenshot/import-data.png)

### Step 3: Explore the data

I inspected the DataFrame shape and column names to confirm the six feature columns and the target column.

```python
df.shape
df.columns
```

The result confirms that the dataset contains:

- Six numerical biomechanical feature columns.
- One target column named `class`.

![Exploring the data](screenshot/exploring-data.png)

### Step 4: Move the target column

XGBoost requires the target value to be the first column in the training CSV.

```python
cols = df.columns.tolist()
cols = cols[-1:] + cols[:-1]
df = df[cols]
```

I verified the updated column order before splitting or uploading the data.

![Moving the target column](screenshot/moved-target-comn.png)

### Step 5: Split the data

I first separated 80% of the data for training and 20% for test and validation.

```python
from sklearn.model_selection import train_test_split

train, test_and_validate = train_test_split(
    df,
    test_size=0.2,
    random_state=42,
    stratify=df["class"]
)
```

I then split the remaining 20% equally into test and validation sets.

```python
test, validate = train_test_split(
    test_and_validate,
    test_size=0.5,
    random_state=42,
    stratify=test_and_validate["class"]
)
```

Stratification preserved a representative class distribution in each subset. The random-state value makes the split repeatable.

![Splitting the data](screenshot/splitting-data.png)

### Step 6: Upload CSV files to Amazon S3

Each DataFrame was converted to CSV without the pandas index or column headers. XGBoost's SageMaker container can consume this CSV format directly.

```python
def upload_s3_csv(filename, folder, dataframe):
    csv_buffer = io.StringIO()
    dataframe.to_csv(csv_buffer, header=False, index=False)
    s3_resource.Bucket(bucket).Object(
        os.path.join(prefix, folder, filename)
    ).put(Body=csv_buffer.getvalue())
```

The dataset was uploaded into separate S3 prefixes for training, validation, and testing:

```text
s3://<bucket>/lab3/train/vertebral_train.csv
s3://<bucket>/lab3/validate/vertebral_validate.csv
s3://<bucket>/lab3/test/vertebral_test.csv
```

![Uploading datasets to S3](screenshot/uploadng-to-S3.png)

### Step 7: Train the XGBoost model

I retrieved the SageMaker XGBoost container for the notebook's AWS region and configured the binary logistic regression hyperparameters.

```python
hyperparams = {
    "num_round": "42",
    "eval_metric": "auc",
    "objective": "binary:logistic"
}
```

The training job used:

- One managed training instance.
- The `train` and `validation` S3 data channels.
- CSV input content type.
- An S3 output location for the trained model artifact.

The training call started a managed SageMaker training job:

```python
xgb_model.train(
    input_data_config=data_channels,
    logs=False
)
```

![Training the SageMaker model](screenshot/training-model.png)

## 7. Training Configuration

| Setting | Value |
|---|---|
| Framework | XGBoost |
| Container version | `1.0-1` |
| Instance count | 1 |
| Training instance | `ml.m5.4xlarge` |
| Objective | `binary:logistic` |
| Evaluation metric | AUC |
| Training rounds | 42 |
| Training channel | `train` |
| Validation channel | `validation` |
| Input format | CSV |

SageMaker managed training settings can differ by AWS Region and account permissions. Model training should only use instance types enabled for the account and supported in the selected Region.

## 8. Dataset Split Summary

The final split is intended to produce one representative subset for each stage:

| Dataset | Purpose |
|---|---|
| Training | Fit the XGBoost model |
| Validation | Evaluate training iterations and tune the model |
| Test | Hold out data for later final evaluation |

The test set is held back in this lab and evaluated in a later SageMaker lab.

## 9. Cleanup

After completing the notebook and training job:

1. Stop or delete the SageMaker notebook instance if it is no longer needed.
2. Delete test or temporary training datasets from S3 if they are no longer required.
3. Review SageMaker training jobs and model artifacts.
4. Review the AWS billing dashboard for resources that may still incur charges.
5. Remove unused IAM roles or policies only when they are not used by other projects.

The SageMaker training job should be inspected after completion. Notebook instances, retained S3 objects, endpoints, and training artifacts can have separate cost implications.

## 10. Key Learnings

This lab demonstrated:

- How to prepare a binary classification dataset for XGBoost.
- Why XGBoost expects the target as the first CSV column.
- How to create representative data splits with stratification.
- How to upload in-memory pandas data to Amazon S3.
- How SageMaker training channels map to S3 datasets.
- How to configure an XGBoost training container and hyperparameters.
- How to start a managed SageMaker training job.
- The distinction between training, validation, and test datasets.

## 11. Project Structure

```text
aws-sagemaker-lab/
├── README.md
├── scripts/
│   └── lab-overview.md
└── screenshot/
    ├── accesinng-notebook.png
    ├── exploring-data.png
    ├── import-data.png
    ├── moved-target-comn.png
    ├── opening-notebook.png
    ├── splitting-data.png
    ├── training-model.png
    └── uploadng-to-S3.png
```

## 12. Dataset Attribution

The Vertebral Column dataset was obtained from:

> Dua, D. and Graff, C. (2019). UCI Machine Learning Repository. University of California, Irvine, School of Information and Computer Science.

The data was originally built by Dr. Henrique da Mota during a medical residence period in the Group of Applied Research in Orthopaedics, Centre Médico-Chirurgical de Réadaptation des Massues, Lyon, France.

## Security Notice

This repository is for educational and portfolio purposes.

Do not commit AWS credentials, access keys, session tokens, private notebook credentials, or sensitive patient data. Review screenshots before publishing to ensure account IDs, usernames, bucket names, and resource names are not confidential.

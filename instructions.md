Overview
In modern semiconductor manufacturing, every product passes through hundreds of production steps monitored by numerous sensors. These sensors continuously record measurements such as temperature, pressure, voltage, and other process variables.

Although most manufactured products satisfy quality standards, a small fraction contain hidden defects that can reduce performance or cause complete failure. Identifying these defective products as early as possible is critical for improving manufacturing efficiency and reducing production costs.

In this competition, you are given sensor measurements collected during the manufacturing process. Your task is to build a machine learning model that predicts whether each manufactured product is normal (Pass) or defective (Fail).

The dataset contains high-dimensional numerical features with missing values, making this a challenging real-world classification problem.

Start

6 months ago
Close

2 months to go
Description
The dataset consists of sensor measurements collected from a semiconductor manufacturing process.

Training Set

The training set contains:

Unique sample ID Hundreds of numerical sensor measurements Target label indicating product quality

Target labels:

Value	Meaning
0	Pass (Normal)
1	Fail (Defective)
Evaluation
Evaluation Metric

Submissions are evaluated using the Receiver Operating Characteristic Area Under the Curve (ROC-AUC).

ROC-AUC measures how well your model ranks defective products above normal products, regardless of the decision threshold.

A perfect classifier achieves a score of 1.000, while a random classifier scores approximately 0.500.

Citation
Asliddin Abdurakhimov. SECOM Defect Detection Challenge. https://www.kaggle.com/competitions/secom-defect-detection-challenge, 2026. Kaggle.


Dataset Description
The dataset contains sensor measurements collected from a semiconductor manufacturing process. Each sample represents a manufactured product described by hundreds of numerical process measurements. The objective is to predict whether the product passes quality inspection or contains a manufacturing defect.

The data has been divided into a training set and a test set. The target labels are provided only for the training set.

Files train.csv

The training dataset used to develop machine learning models.

Each row represents a single manufactured product and includes:

id — Unique identifier for each sample. time — Timestamp indicating when the measurements were recorded. Sensor features — Numerical measurements collected during the manufacturing process. target — Quality label of the product.

Target values:

0 — Pass (Normal product) 1 — Fail (Defective product) test.csv

The test dataset contains the same input features as the training set but does not include the target column.

Participants must predict the probability that each product is defective.

sample_submission.csv

A sample submission file showing the correct format for submissions.

The file contains two columns:

id — Sample identifier. target — Predicted probability that the product is defective (a value between 0 and 1).

Example:

id,target 1200,0.812 1201,0.143 1202,0.567

Columns Column Description id Unique identifier for each sample. time Timestamp associated with the manufacturing process. Sensor features Numerical measurements collected from manufacturing sensors. Feature names correspond to different process variables. target Product quality label (available only in train.csv). 0 = Pass, 1 = Fail. Missing Values

Some sensor measurements contain missing values, reflecting real-world manufacturing conditions. Participants are responsible for choosing appropriate preprocessing or imputation techniques.

Task

Build a machine learning model that predicts the probability that each product in the test set is defective.

Predictions should be submitted as probabilities between 0 and 1, where larger values indicate a higher likelihood that the product is defective.

Files
3 files

Size
5.89 MB

Type
csv

License
CC0: Public Domain

sample_submission.csv(2.63 kB)

2 of 2 columns


id

target
Label	Count
1.00 - 157.40	30
157.40 - 313.80	31
313.80 - 470.20	29
470.20 - 626.60	26
626.60 - 783.00	32
783.00 - 939.40	32
939.40 - 1095.80	27
1095.80 - 1252.20	36
1252.20 - 1408.60	36
1408.60 - 1565.00	35
1
1565
Label	Count
0.50 - 0.50	314
0.5
0.5
246
0.5
1315
0.5
444
0.5
296
0.5
1295
0.5
1239
0.5
1432
0.5
973
0.5
283
0.5
553
0.5
726
0.5
1122
0.5
1274
0.5
337
0.5
512
0.5
792
0.5
643
0.5
1032
0.5
1396
0.5
959
0.5
1525
0.5
1442
0.5
264
0.5
1541
0.5
1529
0.5
798
0.5
1208
0.5
1474
0.5
1493
0.5
1142
0.5
530
0.5
116
0.5
527
0.5
1036
0.5
834
0.5
865
0.5
232
0.5
154
0.5
140
0.5
1360
0.5
903
0.5
1479
0.5
1283
0.5
1498
0.5
1156
0.5
1563
0.5
954
0.5
1090
0.5
1478
0.5
390
0.5
Data Explorer
5.89 MB

sample_submission.csv

test.csv

train.csv

Summary
3 files

1187 columns


Download All
Metadata
License
CC0: Public Domain
# EXPERIMENT 5
## DISEASE CLASSIFICATION USING BIOMEDICAL DATASETS

### AIM
To classify biomedical observations into disease classes using supervised machine learning.

### INPUT
A CSV dataset with rows as samples, numerical biomedical predictors and one categorical class column named `Disease`.

Example: `biomedical_dataset.csv`

### INPUT FILE / PARAMETERS
- File name / model: biomedical_dataset.csv
- Variable(s): data, X, Y, XTrain, XTest, YTrain, YTest, tree, predictedLabels, accuracy, confusionMatrix

### THEORY / PRINCIPLE
Biomedical classification uses measured features to predict predefined classes. This experiment demonstrates data cleaning, missing-value imputation, train/test separation, decision-tree training, prediction and performance evaluation.

### PROCESSING FLOWCHART
<img width="1097" height="355" alt="image" src="https://github.com/user-attachments/assets/55a7a5f7-2b3e-4b69-a94a-e31396f9dd46" />


### PROCEDURE
1. Load and inspect the dataset.
2. Separate the disease label from predictors.
3. Select numerical predictors.
4. Impute missing values using the median.
5. Partition data into training and test sets.
6. Train a decision tree.
7. Predict the test set.


### EXPECTED OBSERVATIONS

The following five observations are to be obtained from the MATLAB run and recorded in the practical record.

| No. | Observation to Record  | Unit / Remark |
|---|---|---|
| 1 | Heart rate  | bpm |
| 2 | Time constant  | s |
| 3 | Mean simulated pressure  | mmHg |
| 4 | Maximum simulated pressure  | mmHg |
| 5 | Minimum simulated pressure  | mmHg |

### EXPECTED FIGURE / OUTPUT

## FIGURE 1
## FIGURE 2
## FIGURE 3
## FIGURE 4

### RESULT

The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.





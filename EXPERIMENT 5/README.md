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

The following five observations are to be obtained from the MATLAB run and recorded in the student's practical record.

| No. | Observation to record | Student observation | Unit / remark |
|---|---|---|---|
| 1 | Total samples | ________________ | Number |
| 2 | Number of predictors | ________________ | Number |
| 3 | Training/test sample counts | ________________ | Number |
| 4 | Test accuracy | ________________ | Percentage (%) |
| 5 | Precision, recall and F1 for a class | ________________ | Values (0–1) |

### EXPECTED FIGURE / OUTPUT

## FIGURE 1

<img width="970" height="476" alt="image" src="https://github.com/user-attachments/assets/dee58e88-20a9-46dc-9bf8-c114354442cd" />

## FIGURE 2

<img width="662" height="508" alt="image" src="https://github.com/user-attachments/assets/05441172-093e-4289-9154-ba586d4b8c24" />

## FIGURE 3

<img width="633" height="517" alt="image" src="https://github.com/user-attachments/assets/edee0243-ecbd-467b-b08a-f40f7786ec61" />

## FIGURE 4

<img width="650" height="503" alt="Screenshot 2026-11-30 101457" src="https://github.com/user-attachments/assets/6488566a-c6bb-4b2e-9a71-830a90852a9b" />


### RESULT

The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.





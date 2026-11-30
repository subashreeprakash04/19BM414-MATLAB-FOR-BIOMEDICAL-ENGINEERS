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

The MATLAB output consists of a confusion matrix and a decision tree visualization.

The student's actual output may differ depending on the supplied dataset and parameter values.

**Expected Figure 5:** Representative MATLAB output for Disease Classification Using Biomedical Datasets.

**Expected output interpretation:** The confusion matrix should show correct predictions mainly on the diagonal. Actual performance depends on the supplied biomedical dataset.

### RESULT

The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.

**Final result / value:**

______________________________________________________________________________

**Conclusion:**

______________________________________________________________________________
8. Calculate accuracy and class-wise metrics.
9. Display the confusion matrix and tree.




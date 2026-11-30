
# EXPERIMENT 8

## BIOMEDICAL DATA VISUALIZATION

### AIM

To visualize biomedical measurements using multiple MATLAB graph types and calculate summary statistics.

### INPUT

Teaching biomedical data are generated in the program. They can be replaced with a faculty-approved CSV/MAT dataset.

### INPUT FILE / PARAMETERS

File name / model: MATLAB script

| Parameter | Description |
|---|---|
| t | Time (0 to 60 seconds) |
| heartRate | Heart rate measurements (bpm) |
| SpO2 | Oxygen saturation (%) |
| temperature | Body temperature (°C) |
| rng(10) | Random number seed |

### THEORY / PRINCIPLE

Biomedical visualization is important for identifying trends, variability, distributions and relationships. Line plots, histograms, boxplots and scatter plots provide complementary views of biomedical measurements.

### PROCESSING FLOWCHART

```text
Start
  |
  v
Generate or Import Biomedical Measurements
  |
  v
Plot Physiological Time Series
  |
  v
Create Two-Variable Time Plot
  |
  v
Create Histogram
  |
  v
Create Boxplot
  |
  v
Create Scatter Plot
  |
  v
Calculate Summary Statistics
  |
  v
Display Results
  |
  v
Stop
```

*Figure 8. Processing flow for Biomedical Data Visualization.*

### PROCEDURE

1. Generate or import the biomedical measurements.
2. Plot a physiological time series.
3. Create a two-variable time plot.
4. Create a histogram.
5. Create a boxplot.
6. Create a scatter plot.
7. Calculate means, standard deviation, minimum and correlation.


### EXPECTED OBSERVATIONS

| S.No. | Observation | Student Observation | Unit / Remark |
|---|---|---|---|
| 1 | Mean heart rate | __________ | bpm |
| 2 | Standard deviation of heart rate | __________ | — |
| 3 | Mean SpO2 | __________ | % |
| 4 | Minimum SpO2 | __________ | % |
| 5 | Correlation coefficient | __________ | — |

### EXPECTED FIGURE / OUTPUT

The MATLAB program generates the following five graphical outputs:

1. **Heart Rate Time Series:** Shows heart rate variation with time.
2. **Heart Rate and SpO2:** Shows both measurements over time.
3. **Heart Rate Histogram:** Shows the distribution of heart rate values.
4. **Biomedical Boxplot:** Shows the distributions of heart rate, SpO2 and temperature.
5. **Heart Rate versus SpO2:** Shows the relationship between heart rate and oxygen saturation.


### RESULT

The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.


**Conclusion:**

________________________________________________________


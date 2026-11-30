
# EXPERIMENT 6: Simulation of Heart Dynamics

## AIM:

To simulate simplified cardiac activation and pressure dynamics in MATLAB.

## INPUT:

No external dataset is required. Inputs are heart rate, time step, time constant, baseline pressure and peak pressure.

## INPUT FILE / PARAMETERS:

File name / model: MATLAB Script

| Parameter | Value | Description |
|---|---:|---|
| HR | 72 bpm | Heart rate |
| tau | 0.20 s | Time constant |
| Tend | 10 s | Simulation time |
| dt | 0.001 s | Time step |
| baseline | 40 mmHg | Baseline pressure |
| peak | 120 mmHg | Peak pressure |

## THEORY / PRINCIPLE:

A dynamic physiological system describes how a variable changes over time. In this experiment, a periodic cardiac activation signal is used to drive a first-order pressure response.

The heart rate controls the repetition frequency of the activation signal, while the time constant controls how quickly the pressure approaches its target value.

A smaller time constant produces a faster response, whereas a larger time constant produces a slower response.

This is a simplified educational model and not a clinical patient model.

## PROCESSING FLOWCHART:

<img width="1097" height="355" alt="image" src="https://github.com/user-attachments/assets/d17bcce4-e703-4fc5-a6ae-814929f3f9ad" />


## PROCEDURE:

1. Open MATLAB and create a new script.
2. Set the heart rate and model parameters.
3. Generate a periodic cardiac activation signal.
4. Initialize the pressure with the baseline value.
5. Use a first-order difference equation to simulate pressure.
6. Plot the cardiac activation signal.
7. Plot the simulated pressure waveform.
8. Compare activation signals at different heart rates.
9. Record the numerical model outputs.


## EXPECTED OBSERVATIONS:

The following five observations are to be obtained from the MATLAB run and recorded in the practical record.

| No. | Observation to Record  | Unit / Remark |
|---|---|---|
| 1 | Heart rate | bpm |
| 2 | Time constant | s |
| 3 | Mean simulated pressure | mmHg |
| 4 | Maximum simulated pressure | mmHg |
| 5 | Minimum simulated pressure | mmHg |

## EXPECTED FIGURE / OUTPUT:

The MATLAB program generates three outputs:

1. **Cardiac Activation:** 
2. **Simulated Pressure:**
3. **Heart Rate Comparison:** 

**Expected Output Interpretation:**

The activation signal should repeat at the selected heart rate, while the pressure waveform follows the activation with smoothing caused by the time constant.

The actual output may vary depending on the selected parameter values.

## RESULT:

The experiment was performed successfully using MATLAB. The simplified cardiac activation and pressure dynamics were simulated, and the expected biomedical output was obtained.

**Final Result / Value:**

____________________________________________________________________

**Conclusion:**

____________________________________________________________________


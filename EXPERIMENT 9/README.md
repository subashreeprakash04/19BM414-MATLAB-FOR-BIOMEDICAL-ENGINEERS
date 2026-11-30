
# EXPERIMENT 9

## SIMULINK MODEL FOR PHYSIOLOGICAL SYSTEMS

### AIM

To create and simulate a simple closed-loop physiological system using Simulink.

### INPUT

No external dataset is required. Inputs are the reference step, controller gain, transfer function, solver and simulation time.

### INPUT FILE / PARAMETERS

File name / model: Biomedical_Physiological_Feedback

| Parameter | Value |
|---|---|
| Reference input | Step |
| Controller gain | 2 |
| Plant transfer function | 1/(5s+1) |
| Solver | ode45 |
| Simulation time | 30 seconds |
| Sensor gain | 1 |

### THEORY / PRINCIPLE

Simulink represents dynamic systems as connected blocks. The model contains a reference input, error summation, proportional controller, physiological plant, sensor feedback and Scope.

### PROCESSING FLOWCHART

```text id="e9flow"
Start
  |
  v
Open or Create Simulink Model
  |
  v
Add Step, Sum, Gain, Transfer Function,
Scope and Feedback Blocks
  |
  v
Connect Forward and Feedback Paths
  |
  v
Set Solver and Stop Time
  |
  v
Run the Simulation
  |
  v
Inspect the Scope Waveform
  |
  v
Record Response Characteristics
  |
  v
Stop
```

*Figure 9. Processing flow for Simulink Model for Physiological Systems.*

### PROCEDURE

1. Open or create the Simulink model.
2. Add Step, Sum, Gain, Transfer Function, Scope and feedback blocks.
3. Connect the forward and feedback paths.
4. Set the solver and stop time.
5. Run the simulation.
6. Inspect the Scope waveform.
7. Record response characteristics and attach the block diagram.


### EXPECTED OBSERVATIONS

| No. | Observation to Record | Student Observation | Unit / Remark |
|---|---|---|---|
| 1 | Reference input | Step input | — |
| 2 | Controller gain | 2 | — |
| 3 | Plant transfer function | 1/(5s + 1) | — |
| 4 | Simulation time | 30 | seconds |
| 5 | Observed rise/settling response | Output rises gradually and approaches the reference value smoothly, reaching a steady state | — |

### EXPECTED FIGURE / OUTPUT

The MATLAB program generates the following outputs:

1. **Simulink Block Diagram:** Shows the reference, error, controller, physiological plant, sensor and feedback connections.
2. **Scope Waveform:** Shows the physiological system output response over time.

**Expected output interpretation:** The Scope should show the output moving toward the reference. The actual block diagram and Scope screenshot should be attached by the student.

### RESULT

The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.



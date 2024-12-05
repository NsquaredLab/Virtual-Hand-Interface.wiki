# Virtual Hand Interface
Developed by [Dominik I. Braun](https://github.com/Daserym).

## Hand configurations


## Output

## Input

## Settings
### Control Hand Settings
- "Speed": Describes the frequency (in Hz) of a full kinematic cycle (e.g., flexion - extension cycle)
- "Holding time": Describes the duration (in s) of the holding phase at the extremas of the kinematic cycle (e.g., holding duration of the flexed state). 
- "Resting time": Describes the duration (in s) of the resting phase
- "Use Control Stream": If toggled, allows the control of both control and predicted hand from the external UDP connection. For this, the control hand inputs should be sent concatenated to the predicted hand inputs (as described in Input).
### Predicted Hand Settings
- "Select Prediction Method"
  - "Classification": The Virtual Hand Interface interpolates from the previous Input to the current Input with the provided "Transition Speed". This allows a smooth transition between two different states (e.g., rest to power grasp)
  - "Regression": The Virtual Hand Interface sets the hand position directly from the Input.
- "Transition Speed": Given speed with which it interpolates between different inputs. Only applicable for the "Classification" method.
### Visibility Settings
- "Hide Control Hand": Hides the control hand from the viewport.
- "Hide Predicted Hand": Hides the predicted hand from the viewport.
## Contact
* Dominik I. Braun - dome.braun@fau.de <br> 
Chair of Neuromuscular Physiology and Neural Interfacing | n-squared lab <br> 
Department Artificial Intelligence in Biomedical Engineering | AIBE <br> 
Friedrich-Alexander-Universität Erlangen-Nürnberg | FAU
* Alessandro Del Vecchio - alessandro.del.vecchio@fau.de <br> 
Chair of Neuromuscular Physiology and Neural Interfacing | n-squared lab <br> 
Department Artificial Intelligence in Biomedical Engineering | AIBE <br> 
Friedrich-Alexander-Universität Erlangen-Nürnberg | FAU

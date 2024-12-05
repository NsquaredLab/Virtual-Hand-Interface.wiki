# Virtual Hand Interface
Developed by [Dominik I. Braun](https://github.com/Daserym).

## Hand configurations
The hands are provided by the HTC VIVE [SDK](https://hub.vive.com/storage/docs/en-us/UnityXR/UnityXRHandModel.html), HTC Corporation, New Taipei, Taiwan. They consist of 26 configurable bones (controllable in bold):
1. Palm
2. Wrist
3. **Thumb Root: Carpometacarpal (CMC)**
4. **Thumb joint1: Metacarpophalangeal (MCP)**
5. **Thumb joint2: Interphalangeal (IP)**
6. Thumb tip
7. Index Root
8. **Index joint1: Metacarpophalangeal (MCP)**
9. **Index joint2: Proximal interphalangeal (PIP)**
10. **Index joint3: Distal interphalangeal (DIP)**
11. Index tip
12. Middle root
13. **Middle joint1: Metacarpophalangeal (MCP)**
14. **Middle joint2: Proximal interphalangeal (PIP)**
15. **Middle joint3: Distal interphalangeal (DIP)**
16. Middle tip
17. Ring root
18. **Ring joint1: Metacarpophalangeal (MCP)**
19. **Ring joint2: Proximal interphalangeal (PIP)**
20. **Ring joint3: Distal interphalangeal (DIP)**
21. Ring tip
22. Pinky root
23. **Pinky joint1: Metacarpophalangeal (MCP)**
24. **Pinky joint2: Proximal interphalangeal (PIP)**
25. **Pinky joint3: Distal interphalangeal (DIP)**
26. Pinky tip

In the virtual hand interface, all moveable joints are configured for their respective range of motion:
* x: Extension/Flexion
* y: Supination/Pronation
* z: Abduction/Adduction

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

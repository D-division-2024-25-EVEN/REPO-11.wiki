## Activity 2.2: Subsystem List

| SL. No. | Subsystem    |
|---------|--------------|
| 1       | Mouse Unit   |
| 2       | Input Unit   |
| 3       | Indication   |


## FUNCTIONAL CLUSTERING:
![1Screenshot (19)](https://github.com/user-attachments/assets/51bfe84a-cda5-497c-98f1-750034650642)

## Activity 3: Interaction Details

### Subsystem 1: Mouse Unit

| Interaction Type | Subsystem 2                             | Subsystem 3                          |
|------------------|------------------------------------------|--------------------------------------|
| Spatial          | Internally connected via PCB/wires       | Housed in same body and adjacent module |
| Data             | Sends movement and click signal          | Receives indication trigger          |
| Material         | Shares housing and material              | Shares power lines                   |

---

### Subsystem 2: Input Unit

| Interaction Type | Subsystem 1                             | Subsystem 3                         |
|------------------|------------------------------------------|-------------------------------------|
| Spatial          | Mounted close, shares circuit board      | Connected on same PCB               |
| Data             | Receives physical input data             | Sends control signals               |
| Material         | Shares power circuit                     | Connects via traces or microcontroller |

---

### Subsystem 3: Indication

| Interaction Type | Subsystem 1                             | Subsystem 2                         |
|------------------|------------------------------------------|-------------------------------------|
| Spatial          | Front or top of mouse for visibility     | Nearby on PCB                       |
| Data             | No direct input                          | Receives output trigger             |
| Material         | Uses power from same source              | Electronic components on shared board |

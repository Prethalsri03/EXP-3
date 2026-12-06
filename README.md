## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:Prethal sri S** | | **Reg. No.: 26000045** | |
|---|---|---|---|
| **Date: 3.12.2026** | | **Batch / Section: 26ODJ153** | |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram


**Figure 1:** Staircase wiring – direct connection
<img width="1321" height="824" alt="WhatsApp Image 2026-12-04 at 8 00 12 PM" src="https://github.com/user-attachments/assets/9fcd29c6-bfa0-4627-adb6-a383133f1c75" />

### Tabulation 1: Truth table – direct connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

<img width="1530" height="1080" alt="WhatsApp Image 2026-12-06 at 4 48 29 PM" src="https://github.com/user-attachments/assets/f3dbfa86-293c-4205-ba50-cae159701ed1" />


## B. CROSS CONNECTION

### Circuit diagram



**Figure 2:** 
<img width="1077" height="771" alt="WhatsApp Image 2026-12-04 at 8 00 26 PM" src="https://github.com/user-attachments/assets/d7ba6641-3de3-4b73-905e-b35ee612e84a" />


### Tabulation 2: Truth table – cross connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

<img width="1080" height="868" alt="WhatsApp Image 2026-12-06 at 4 48 42 PM" src="https://github.com/user-attachments/assets/850746a9-bc9b-46a5-9b55-5603912ff0d7" />

## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation

<img width="783" height="462" alt="image" src="https://github.com/user-attachments/assets/5cfc5637-eb46-4892-a316-e98496e2cff3" />


**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation

<img width="732" height="442" alt="image" src="https://github.com/user-attachments/assets/73a66a86-d11b-49b8-809f-4f86ce299206" />


**Figure 4:** Proteus simulation – cross connection

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.

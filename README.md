## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |SANTHANAPRIYA U  | **Reg. No.:** | 26018423 |
|---|---|---|---|
| **Date:** |04/12/2026 | **Batch / Section:** |260DJ153 |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram
<img width="1280" height="1046" alt="4797a81f-6270-4bed-a731-e6fc9c548144" src="https://github.com/user-attachments/assets/a6148958-ce5e-4dcb-adf5-ad8d9d2bd84f" />



**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1280" height="1063" alt="307a5ef2-c399-4aca-b94d-802746326477" src="https://github.com/user-attachments/assets/eb6edb65-9214-49d9-ac05-c87f06806bbe" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation
<img width="737" height="562" alt="79356de7-bd2e-412a-9a58-cc662aa7e627" src="https://github.com/user-attachments/assets/27605cda-ee84-4155-80b8-1094b307058b" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation
<img width="1062" height="452" alt="92900f60-1bcd-4dcf-b59d-bc5e1b2c6ccb" src="https://github.com/user-attachments/assets/b5e40220-ae7e-4109-bdeb-2ea521ee7f77" />



**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |100  |1668V  |27.8V  |55.6 |100.05 |
| Practical |100 |16.7V |27.8V |55.6V |100.1 |

### B. KCL – Current measurements

| S. No.| Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | V(A) |
|:---:|:---:|:---:|:---:|:---:|
| Theoritical |-1.48A |1.85A |0.56A |52.63A | | |
| Practical |1.58A |1.05A |0.53A |52.6A | | |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.
 
<img width="1280" height="934" alt="614ad0d4-bdb4-4f22-b0ea-e6575986bfd7" src="https://github.com/user-attachments/assets/ac66ebc7-52da-4bee-8ed1-a856032ac49d" />
<img width="1280" height="355" alt="0f71c3be-0ebb-4ede-94fe-1fff4d548dd8" src="https://github.com/user-attachments/assets/bc4727cb-0d58-4a7c-b267-fd67fe44faf6" />

**Figure 5:** KVL calculation

### B. KCL




Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1280" height="1070" alt="74ddf76e-c73a-47b7-9ffe-32054a4cf794" src="https://github.com/user-attachments/assets/3ce4270e-58f0-494d-a932-b555e7ab537e" />
<img width="1280" height="899" alt="c7631139-d95e-4f16-a699-f187d693b00b" src="https://github.com/user-attachments/assets/3425ddec-6875-4b55-bfeb-705580e69423" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.

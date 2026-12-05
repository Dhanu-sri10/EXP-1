## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |DHANUSRI B| **Reg. No.:** |212226040108|
|---|---|---|---|
| **Date:** |09/09/26| **Batch / Section:** |26ODJ102|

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
<img width="863" height="636" alt="Screenshot 2026-12-05 230756" src="https://github.com/user-attachments/assets/5a606834-bd58-4c61-a737-36cbb09945db" />



**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="806" height="690" alt="Screenshot 2026-12-05 230805" src="https://github.com/user-attachments/assets/793267a1-2a28-40ea-8816-3759e941807c" />



**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="950" height="554" alt="Screenshot 2026-12-05 230312" src="https://github.com/user-attachments/assets/df560693-5144-42ba-a127-528c3c3e6499" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1417" height="569" alt="Screenshot 2026-12-05 230404" src="https://github.com/user-attachments/assets/c9c2807b-22d6-440a-8901-cddf7ee90520" />




**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S.No. | Resistor | Resistance | Voltage Drop |
|---|---|---|---|
| 1 | R1 | 4 ohms | 1.42 V |
| 2 | R2 | 15 ohms | 5.34 V |
| 3 | R3 | 9 ohms | 3.20 V |
| | Total voltage drop | | 9.96 V |
| | Supply voltage | | 10 V |


### B. KCL – Current measurements

| S.No. | Branch | Resistance | Current |
|---|---|---|---|
| 1 | Incoming current | — | 0.50 A |
| 2 | Through R2 | 6 ohms | 0.25 A |
| 3 | Through R3 | 9 ohms | 0.16 A |
| 4 | Through R4 | 16 ohms | 0.09 A |
| | Total outgoing current | | 0.50 A |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="720" height="1031" alt="reCORDINGS" src="https://github.com/user-attachments/assets/ca88e176-b949-403a-9d2c-d5107d4f407a" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="668" height="973" alt="recordingssss" src="https://github.com/user-attachments/assets/5c1f1a3e-1981-43aa-b421-61a71b660ac8" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.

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
<img width="520" height="396" alt="Screenshot 2026-12-05 232203" src="https://github.com/user-attachments/assets/6189bf15-79b0-490e-9921-691556393dce" />



**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="493" height="427" alt="Screenshot 2026-12-05 232209" src="https://github.com/user-attachments/assets/bb7ce6a8-7e97-4b86-8922-90e5f1b70b92" />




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
| 1 | R1 | 30 ohms | 16.68 V |
| 2 | R2 | 50 ohms | 27.8 V |
| 3 | R3 | 100 ohms | 55.6 V |
| | Total voltage drop | | 100.08 V |
| | Supply voltage | | 100 V |


### B. KCL – Current measurements

| S.No. | Branch | Resistance | Current |
|---|---|---|---|
| 1 | Incoming current (through R1) | 30 ohms | 1.58 A |
| 2 | Through R2 | 50 ohms | 1.05 A |
| 3 | Through R3 | 100 ohms | 0.53 A |
| | Total outgoing current | | 1.58 A |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.


<img width="506" height="324" alt="Screenshot 2026-12-05 232237" src="https://github.com/user-attachments/assets/82b9ef42-e46b-4e18-8f44-ba137d0f84b7" />

<img width="440" height="132" alt="Screenshot 2026-12-05 232244" src="https://github.com/user-attachments/assets/b79e9d16-8d2f-45b1-b208-ece81fbb305a" />

<
**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="484" height="409" alt="Screenshot 2026-12-05 232251" src="https://github.com/user-attachments/assets/73716b72-8d8c-4200-9a70-c7e298717532" />

<img width="509" height="295" alt="Screenshot 2026-12-05 232304" src="https://github.com/user-attachments/assets/567f0da6-e403-412d-8056-3ec1902fa41a" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.

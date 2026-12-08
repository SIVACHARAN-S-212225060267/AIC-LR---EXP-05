# 5.Design-implement-and-simulate-Active-low-pass-High-pass-and-Band-pass-filter

**Name:** Sivacharan S  |  **Register No.:** 212225060267  |  **Course:** 19EC537 – Analog Integrated Circuits

## AIM
To design and obtain the frequency response of (i) a first-order Low Pass Filter (LPF), (ii) a first-order High Pass Filter (HPF) and (iii) a Band Pass Filter, and also simulate them using LT-Spice.

## APPARATUS and SOFTWARE REQUIRED
| S.No | Name of the Apparatus | Range |
|---|---|---|
| 1 | Function Generator | 3 MHz |
| 2 | DSO | 30 MHz |
| 3 | Dual RPS | (0–30) V |
| 4 | Op-Amp | µA741 |
| 5 | Bread Board | – |
| 6 | Resistors | 1.6K, 10K, 5.86K, 38.8K, 7.9K |
| 7 | Connecting wires and probes | As required |
| 8 | LT SPICE software | – |

## THEORY
**LOW PASS FILTER:** An LPF allows frequencies from 0 to the higher cut-off frequency fH. At fH the gain is 0.707 Amax, and after fH the gain decreases at a constant rate with an increase in frequency. The gain decreases by 20 dB each time the frequency is increased by a factor of 10, so the roll-off rate after fH is 20 dB/decade (6 dB/octave). The frequency f = fH is called the cut-off frequency because the gain of the filter at this frequency is down by 3 dB from its value at 0 Hz. Other equivalent terms are −3 dB frequency, break frequency or corner frequency.

**HIGH PASS FILTER:** The frequency at which the magnitude of the gain is 0.707 times the maximum gain is called the low cut-off frequency fL. All frequencies higher than fL are pass-band frequencies, with the highest frequency determined by the closed-loop bandwidth of the op-amp.

**BAND PASS FILTER:** A band pass filter has a pass band between two cut-off frequencies fH and fL such that fH > fL. Any input frequency outside this pass band is attenuated. There are two types: wide band pass (quality factor Q < 10) and narrow band pass (Q > 10). A wide band pass filter can be formed by cascading a high-pass and a low-pass section. The order of the band pass filter depends on the order of the high-pass and low-pass sections.

## DESIGN: LPF and HPF
Given fH = 1 kHz = 1 / (2πRC). Let C = 0.1 µF, then R = 1.6 kΩ.
For n = 2, α (damping factor) = 1.414, pass-band gain Ao = 3 − α = 3 − 1.414 = 1.586.
Transfer function of the second-order Butterworth LPF: H(s) = 1.586 / (s² + 1.414 s + 1)
Now Ao = 1 + (Rf / R1) = 1.586 = 1 + 0.586. Let R1 = 10 kΩ, then Rf = 5.86 kΩ.

## DESIGN: BAND PASS FILTER
Design a BPF to pass a band of 400 Hz to 2 kHz with a pass-band gain of 4.
1. Select the highest cut-off frequency of the LPF as fH = 2 kHz and the lowest cut-off frequency of the HPF as fL = 400 Hz.
2. Assume C < 1 µF. Let C = 0.1 µF.
3. Calculate R from the expression. Given fH = 2 kHz = 1 / (2π R1 C1): let C1 = 0.1 µF, then R1 = 7.9 kΩ.
4. Given fL = 400 Hz = 1 / (2π R2 C2): let C2 = 0.1 µF, then R2 = 39.8 kΩ.
5. Pass-band gain = 4. Now Ao = 1 + (Rf / Ri), so 2 − 1 = Rf / Ri and Ri = Rf. Let Ri = Rf = 10 kΩ.

## PROCEDURE – LPF and HPF
1. Connect the circuit as shown in the circuit diagram.
2. Select the corresponding cut-off frequency (higher or lower) and determine the values of C and R. Select R1 and Rf depending on the desired pass-band gain Af.
3. Apply a constant-voltage sinusoidal input signal to the non-inverting terminal of the op-amp.
4. Tabulate the output voltage Vo for different values of input frequency.
5. Calculate the pass-band gain, plot the graph of frequency versus voltage gain, and check that it has approximately the same characteristic as the model graph.

## PROCEDURE – BAND PASS FILTER
1. Select the lower and higher cut-off frequencies and calculate R and C for the given frequencies.
2. Design the LPF and HPF separately and then combine them by placing the HPF followed by the LPF (HPF in series with LPF).
3. Connect the circuit as shown in the circuit diagram.
4. Apply a constant-voltage sinusoidal input signal to the non-inverting terminal of the op-amp.
5. Tabulate the output voltage Vo for different values of input frequency.
6. Calculate the pass-band gain, plot the graph of frequency versus voltage gain, and check that it has approximately the same characteristic as the model graph.

**LT-Spice procedure:**
- Double click on the LT-Spice icon.
- A new schematic window opens.
- Pick and place the required components from the library and draw the circuit diagram.
- Complete the connections.
- Save the file by giving a file name.
- Click Run → Edit Simulation Command → select the analysis type → enter the amplitude, time delay and stop time values.
- Click Run → the simulation window opens → place the probe → the output graph is obtained.

---

# LAB RECORD PAGES

## AIM, APPARATUS AND DESIGN
![Aim, apparatus and LPF/HPF design](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-01.jpg)

![Second-order Butterworth design](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-06.jpg)

![Band pass filter design](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-10.jpg)

![Band pass filter design (continued)](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-15.jpg)

## LPF – CIRCUIT DIAGRAM AND MODEL GRAPH
![LPF circuit diagram and model graph](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-02.jpg)

## LPF – TABULATION AND GRAPH
![LPF tabulation](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-04.jpg)

![LPF graph](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-12.jpg)

## HPF – CIRCUIT DIAGRAM AND MODEL GRAPH
![HPF circuit diagram and model graph](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-08.jpg)

## HPF – TABULATION AND GRAPH
![HPF tabulation](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-11.jpg)

![HPF graph](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-13.jpg)

## BPF – CIRCUIT DIAGRAM AND MODEL GRAPH
![BPF circuit diagram and model graph](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-16.jpg)

## BPF – TABULATION AND GRAPH
![BPF tabulation](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-19.jpg)

![BPF graph](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-14.jpg)

## LT SPICE – CIRCUIT AND WAVEFORM
**LPF:**

![LPF LT Spice circuit](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-03.jpg)

![LPF LT Spice waveform](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-05.jpg)

**HPF:**

![HPF LT Spice circuit](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-07.jpg)

![HPF LT Spice waveform](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-09.jpg)

**BPF:**

![BPF LT Spice circuit](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-17.jpg)

![BPF LT Spice waveform](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-18.jpg)

## RESULT
![Result](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-05/main/page-20.jpg)

Thus the active low pass, high pass and band pass filters were designed and their performance was successfully tested using op-amp IC 741 and LT SPICE.

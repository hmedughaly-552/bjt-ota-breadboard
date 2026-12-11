# Discrete BJT Differential-Pair OTA: Breadboard Build and Characterization

I investigated the use of a single ended output differential amplifier with a current mirror load as an OTA. I built it on a breadboard, with hand calculations and LTspice as the reference. This is the first stage of a longer project: two-stage Miller-compensated OTA.



## Summary of results

|Parameter|Measured|Expected / reference|Method|
|-|-|-|-|
|Tail current|1.66 mA|1.64 mA (hand calc)|Voltage across R9 (Q6 emitter resistor) ÷ 1 kΩ|
|Differential gain, 1 kHz, unloaded| 1.0 × 10³ ( 60 dB)| 2 × 10³ (LTspice default models)|1 kHz,  1 mVpp in|
|Transconductance gm|36 – 39 mS|32 mS (I_tail / 2V_T)|Loaded gain; 1 nF pole|
|Output resistance Rout|26 – 28 kΩ|–|Loaded gain; 1 nF pole|
|Effective Early voltage (NPN ‖ PNP)| 22 V ( 45 V each if equal)| 54 V (LTspice defaults: = 100 V NPN, = 120 V PNP)|Rout × I\_C|
|−3 dB bandwidth, unloaded| 107 kHz ( 55 pF total output capacitance)|–|Point-by-point sweep|
|−3 dB bandwidth, 1 nF on output| 5.4 kHz; unity-gain = 5.5 MHz|gm / 2πC|Point-by-point sweep|
|CMRR at 1 kHz| 93 dB (± 3 dB, noise-limited)|–|5 Vpp common-mode drive|
|DC wander of Vo2 over  12 min| 0.9 Vpp (no degeneration) →  0.25 Vpp (1 kΩ degeneration)|–|DC-coupled scope capture|

All values are read from oscilloscope captures at room temperature and carry roughly ±10 % uncertainty unless stated.

## Circuit

![Schematic](schematic/ota_schematic.png)
![Breadboard build](photos/breadboard.jpg)


With VAF = 45 V in both transistor models, LTspice gives 946 V/V (0.946 Vpp for 1 mVpp in), consistent with the measured ≈ 1000 V/V. VAF was chosen from the measured Rout, so this checks that the model matches the bench rather than measuring VAF independently.

LTspice file: [OTA_1.asc](schematic/OTA_1.asc)

the supplies values measured at the board are -10.047 V and +10.147 V.
the tail current is 1,66mA.

Q2's base is the signal input and is the inverting input (raising it pulls the output down). Q1's base is grounded and is the non-inverting input. The output is the Q2/Q4 collector node (Vo2), a high-impedance current-source node.

Hand-calculation relations used:

* I_ref = (|V−| − V_BE) / (R1 + R10), and I_tail ≈ I_ref.
* gm = I_tail / (2·V_T) ≈ 32 mS (each side carries I_tail/2)
* Rout = ro2 ‖ ro4 ≈ V_A,eff / (I_tail / 2)
* A_v = gm · Rout

## Measurement setup

* Signal source: Rigol DG1022, Load set to High-Z, 1 Vpp at 1 kHz, offset 0 V.
* Input divider: 10 kΩ in series, 10 Ω to ground (1000:1, 1 mVpp at Q2's base). A divider is used because the generator's minimum amplitude and offset error are comparable to the OTA's few-millivolt linear window.
* Oscilloscope: Siglent SDS-series, probe 1× for the input and 10× for the output, AC-coupled for signals, DC-coupled for drift logs.
* Loads: connected through a 10 µF electrolytic so they load the signal without shifting the DC operating point.
* Room temperature: \~27-28 °C.

![Measurement bench](photos/my_bench.jpg)


## Results

### Gain, transconductance and output resistance

![Unloaded gain](measurements/gain_unloaded_1kHz.jpg)

Unloaded, the output is 1.01 Vpp for 1 mVpp in: A\_v ≈ 1.0 × 10³ (60 dB).

![Loaded gain](measurements/gain_loaded_10k.jpg)

With a 10 kΩ AC load the output drops to 280 mVpp (A\_v,L ≈ 282). From A\_v,L = gm · (Rout ‖ R\_L): **Rout ≈ 26 kΩ, gm ≈ 39 mS**.

A second independent extraction comes from the frequency response with 1 nF on the output (below): **Rout ≈ 28 kΩ, gm ≈ 36 mS**. The measured gm is 12–22 % above the hand-calculated 32 mS, probably because of cursor readings on noisy traces and components tolerances.

Rout × I\_C ≈ 22 V gives an effective Early voltage of ≈ 45 V per device if NPN and PNP are equal, well below the  100 V (NPN) and  120 V (PNP) of the default LTspice models, whose parallel combination is  54 V. This is why the measured gain is about half of the simulated gain.

### Frequency response

Unloaded (output capacitance is probe plus breadboard, and the transistors own collector capacitances of course):

![Bode, unloaded](measurements/bode_unloaded.jpg)

The −3 dB point is ≈ 107 kHz, which with Rout ≈ 27 kΩ implies ≈ 55 pF of total output capacitance. Between 100 kHz and 600 kHz the roll-off is steeper than a single pole, and above 1 MHz the output is comparable to the noise floor and possibly to direct feedthrough from the input, so those points are unreliable.

With 1 nF from the output to ground (swamps the parasitics):

![Bode, 1 nF](measurements/bode_1nF.jpg)

|f|Vout (≈ 1 mVpp in)|
|-|-|
|1 kHz|928 mV|
|10 kHz|448 mV (−6.3 dB)|
|100 kHz|53 mV (−24.9 dB)|
|500 kHz|12 mV (−37.8 dB)|

A single-pole fit with fc ≈ 5.4 kHz matches all four points within ≈ 1.5 dB. With C ≈ 1.05 nF this gives Rout ≈ 28 kΩ, and the extrapolated unity-gain frequency f\_u ≈ A\_v0 · fc ≈ 5.5 MHz gives gm = 2π · f\_u · C ≈ 36 mS. Points are single scope readings (± 1 dB).

### Common-mode rejection

![CMRR](measurements/cmrr_5Vpp.jpg)

Both bases tied together and driven with 5 Vpp at 1 kHz produce ≈ 107 mVpp at the output: A\_cm ≈ 0.021 (−33 dB). With A\_d ≈ 1000 (60 dB), **CMRR ≈ 93 dB**. The output noise floor is ≈ 40–50 mVpp, so the uncertainty is about ± 3 dB.

Output noise floor with the generator off (AC-coupled, 20 mV/div; 20Mhz bandwith limited):

![Noise floor](measurements/noise_floor.jpg)


### DC stability

Vo2 logged DC-coupled for ≈ 12 minutes (50 s/div):

|No emitter resistors on the tail mirror|1 kΩ emitter resistors on Q5, Q6|
|-|-|
|![Drift without degeneration](measurements/drift_no_degeneration.jpg)|![Drift with degeneration](measurements/drift_with_degeneration.jpg)|
|≈ 0.9 Vpp wander|≈ 0.25 Vpp wander|

The residual ≈ 0.25 Vpp corresponds to ≈ 0.2 mV at the input, equivalent to roughly 0.1 °C of temperature difference between Q1 and Q2 (V\_BE changes ≈ −2 mV/°C). With both inputs at 0 V, Vo2 sits near 8.4–8.7 V, close to the upper rail: With perfectly matched transistors it would sit at Vo1 ≈ V+ − V_EB ≈ 9.4 V, so the  1 V difference corresponds to only about 1 mV of input-referred offset. With a gain of 1000, the open-loop operating point is set by millivolt-level mismatches, which is why OTAs are normally used with feedback.

## first build failure

**Thermal creep in the tail mirror.** I first built the tail mirror without emitter resistors, for a 2 mA tail current. Over several minutes the tail current crept from 2 mA to over 4 mA and Vo2 drifted erratically. It took me a while to find the cause: Q6 dissipates about 19 mW with ≈ 9 V across it, so its V_BE falls (≈ −2 mV/°C) while Q5, which dissipates almost nothing, stays cool, and the mismatch raises the current further. With 1 kΩ emitter resistors on Q5 and Q6 (negative feedback), the tail current stayed flat at ≈ 1.66 mA.




## Next steps

1. The output node is sitting at about 8.4V giving much headroom for the negative swing and only a little for the positive one. Therefore, i will soon add a DC servo (integrator from the output back to Q1's base) and measure its effect on offset.
2. Design a two-stage Miller-compensated OTA.

## Repository layout

```
schematic/      LTspice file and schematic image
measurements/   scope captures and plots
photos/         breadboard photos
```

## License

MIT


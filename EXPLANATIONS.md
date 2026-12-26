# NanoVNA-F V2 explanations

Reference notes for the NanoVNA-F V2 used in this project. The analyzer measures RF devices from 50 kHz to 3 GHz.

## What the analyzer does

The analyzer measures how a radio-frequency device handles a signal.

It sends a small RF tone out **PORT1**, then listens to two things:

- How much of that tone comes back to PORT1. That is reflection, shown as **S11**.
- How much of that tone arrives at **PORT2**. That is transmission, shown as **S21**.

It repeats this across a frequency sweep. Because it records both strength and phase, the same measurement can be shown as return loss, VSWR, impedance, a Smith chart, cable loss, or filter response.

## How it works

**PORT1** is the source. It transmits the test signal and listens for reflections.  
**PORT2** is the receive port. It listens for whatever made it through the device under test.

- **S11** is reflection at PORT1. Use it for antennas, impedance, VSWR, cable faults, and matching.
- **S21** is transmission from PORT1 to PORT2. Use it for filters, cable loss, attenuators, and amplifiers.

The analyzer measures S11 and S21 directly. To get S22 and S12, swap the device around and measure again.

At each frequency point the instrument generates a test tone, sends it out PORT1, separates the reflected wave from the outgoing wave, mixes the received signals down to a low intermediate frequency, and computes magnitude and phase.

Calibration matters because cables, connectors, and the analyzer itself add error. Open, short, and load on PORT1 correct reflection. Thru from PORT1 to PORT2 corrects transmission.

## What to connect to PORT1 and PORT2

**PORT1** is the source port. Connect the device to measure there. **PORT2** is the receive port. Use it when the measurement needs to see what gets through the device.

### One-port checks

Use PORT1 only. Leave PORT2 empty.

- Antenna
- 50 Ω load
- Open or short
- Cable end, for length or fault checks
- Matching network input
- Single-connector demo-board circuits

### Two-port checks

Connect the device input to PORT1 and the output to PORT2.

- Coax cable
- Filter
- Attenuator
- Amplifier, if it can handle the analyzer’s small output level
- One path of a splitter or coupler, with unused ports terminated in 50 Ω

### Calibration parts

- Open, short, and 50 Ω load go on PORT1
- Thru connects PORT1 to PORT2

Use the same cables and adapters that will be used for the real measurement.

## What gets through the device

“What gets through the device” is the part of the test signal that enters one side and comes out the other side.

1. PORT1 sends a small RF signal into the input.
2. The device may pass, weaken, or block that signal.
3. PORT2 measures whatever arrives at the output.

That passed-through signal is S21.

- A short coax cable lets almost all of the signal through, so S21 stays near 0 dB.
- A filter lets its passband through and blocks other frequencies.
- An attenuator lets the signal through, but weaker.
- A disconnected path lets almost nothing through, so S21 falls to the isolation floor.

PORT1 still watches what bounces back from the input. PORT2 watches only what made it to the output.

## Open SMA cable

An open SMA cable is a one-port measurement. Screw one end onto PORT1, leave the far SMA end open, and leave PORT2 empty.

The open far end reflects almost all of the signal, so S11 stays near 0 dB. The difference from a bare open port is delay: the wave travels down the cable and back, so phase changes as frequency rises. On the Smith chart the point walks around the outer rim. A longer cable makes that rotation faster.

S21 stays near the isolation floor because nothing is feeding PORT2.

## VHF/UHF antenna SWR

Use PORT1 only. Screw the antenna onto PORT1 and leave PORT2 empty.

The analyzer sends the test signal out PORT1 and measures what the antenna reflects. From that reflection it shows SWR and frequency response. A good match is a low SWR dip, often near 1.5 or lower at the intended frequency.

Before the sweep, calibrate PORT1 with open, short, and load over the span being checked, using the same adapter or jumper that will sit between the analyzer and the antenna.

### How to start the PORT1 test

The NanoVNA-F V2 has no separate start button. Once PORT1 is set up, it sweeps continuously.

1. Set START and STOP to the antenna band. For 2 m, use about 140 MHz to 150 MHz. For 70 cm, use about 420 MHz to 450 MHz.
2. Calibrate PORT1: CAL, RESET, CALIBRATE, then OPEN, SHORT, and LOAD. Tap DONE and SAVE.
3. Display S11 as SWR. S11 log magnitude can stay on as a second trace.
4. Connect the antenna to PORT1. Leave PORT2 empty.
5. Move the marker to the lowest SWR point and read that frequency.

If the sweep was paused, resume it from STIMULUS.

## Demo board single connections

Single-connection circuits on the RF demo board use PORT1 only. That is the upper SMA jack, marked TX and S11. Leave PORT2 empty.

On the common 18-circuit NanoVNA demo board, the single-port circuits are:

| Circuit | What it is |
| --- | --- |
| 1, 2 | RLC networks |
| 3 | 33 Ω resistor |
| 4 | 75 Ω resistor |
| 7 | RC series |
| 8 | LC series |
| 9 | Capacitor |
| 10 | Inductor |
| 13 | Short |
| 14 | Open |
| 15 | 50 Ω load |

Display those as S11 Smith, or SWR for the 33 Ω and 75 Ω resistors.

Circuits with two connectors need both ports: PORT1 to the input, PORT2 to the output. Those are the filters, the thru, and the attenuators.

## Measurement functions

### S11 reflection on PORT1

PORT1 sends a small RF signal into the device and measures what comes back. A large reflection means a poor match. A small reflection means the device is absorbing or passing the signal. From S11 the analyzer can show return loss, SWR, and impedance.

### S21 transmission from PORT1 to PORT2

PORT1 sends the signal into the device input. PORT2 measures what comes out the other side. S21 near 0 dB means almost all of the signal got through. A more negative S21 means the device weakened or blocked that frequency.

### S22 and S12 by reversing the device

This NanoVNA drives only PORT1. S22 is reflection at the device output. S12 is transmission from the output back toward the input. Turn the device around to measure them: S11 becomes S22, and S21 becomes S12.

### Frequency sweep

START is the lowest frequency. STOP is the highest. CENTER and SPAN set the same range from the middle. Sweep points can be 11 to 201. At each point the analyzer records S11 and S21 and draws the traces.

### Traces and markers

A trace is one plotted result, such as S11 SWR or S21 log magnitude. The screen can show up to 4 traces. A marker is a cursor that reads frequency and the measured value. Up to 4 markers can be used.

### Marker minimum and maximum tracking

MINIMUM tracking finds the lowest point, such as the best SWR dip or a filter notch. MAXIMUM tracking finds the highest point, such as the peak of a band-pass filter on S21.

## Jobs it is used for

### Antenna SWR, return loss, and resonant frequency

Connect the antenna to PORT1. SWR near 1 means a good match. Return loss is the S11 log-magnitude reading. The resonant frequency is where the dip is lowest.

### Antenna or load impedance

The same PORT1 measurement can be shown as resistance and reactance or on a Smith chart. The usual target is 50 Ω with little reactance. The Smith chart puts 50 Ω at the center, an open at the right, and a short at the left.

### Coax loss and length

Loss is a two-port job: PORT1 to one cable end, PORT2 to the other. S21 shows how much signal the cable loses.

Length is a one-port job: one cable end on PORT1, far end open or shorted. Set the cable velocity factor first. RG405 is often about 0.70.

### Cable faults with TDR

TDR turns the S11 sweep into a distance display. Connect the cable to PORT1. An open, short, connector, or damaged spot appears as a reflection at a distance along the cable.

### Filters, traps, attenuators, splitters, and couplers

These are mostly two-port checks. A filter should pass its intended band on S21. A trap should reject one narrow frequency. An attenuator should reduce the signal by a stated amount. A splitter or coupler is checked one path at a time, with unused ports terminated in 50 Ω.

### Low-power amplifier path

Connect the amplifier input to PORT1 and the output to PORT2, then measure S21. The NanoVNA output is only about −9 to −14 dBm. That suits a small-signal check. A high-gain amplifier can overload PORT2.

### Demo-board circuits

Resistors, capacitors, inductors, and RLC networks use PORT1. Filters, thru, and attenuators use PORT1 and PORT2.

### L/C matching suggestions

After an S11 impedance measurement, the analyzer can calculate inductor and capacitor values that move the load toward 50 Ω. Those values are a starting point. Measure SWR again after the matching network is built or adjusted.

## Display formats

- **Log magnitude:** signal level in dB against frequency. Use it for return loss on S11 and for gain, loss, or filter response on S21.
- **Linear magnitude:** the same strength on a linear scale.
- **Phase:** phase angle against frequency.
- **Group delay:** mainly for S21. Shows delay through a filter or cable.
- **SWR:** standing-wave ratio against frequency, for S11. A value near 1 is a good match.
- **Resistance and reactance:** S11 impedance split into R and X. The 50 Ω target is about 50 Ω resistance and 0 Ω reactance.
- **Q factor:** quality factor. A high Q means a sharp resonance.
- **Smith chart R+jX:** S11 impedance on a circular chart. Center is 50 Ω, right is open, left is short.
- **Smith chart R+L/C:** the same chart, with reactance shown as equivalent inductance or capacitance.
- **Polar:** S11 magnitude and angle.
- **Real and imaginary:** the two parts of the complex S-parameter.

## Setup and calibration

- **Start, stop, center, and span** set the frequency range.
- **Pause and resume** freezes the sweep, then starts it again.
- **Calibration** uses open, short, and load on PORT1, plus thru from PORT1 to PORT2 when S21 will be measured. Calibrate at the end of the cable or adapter that will touch the device.
- **Save and recall** stores up to 7 calibration sets.
- **Electrical delay** compensates for connector or cable delay so phase and the Smith chart are referenced at the device.

For an antenna or other one-port check, open, short, and load are the required steps.

## Extra instrument functions

- **Signal generator:** PORT1 becomes a single-frequency RF source from 50 kHz to 4400 MHz. Above 135 MHz the output level can be stepped.
- **CW pulse:** PORT1 pulse output at one frequency.
- **S1P and S2P storage:** S1P stores S11. S2P stores S11 and S21. Files can be copied to a PC over USB.
- **About:** hardware version, firmware version, and serial number.
- **Brightness, language, and touch test:** convenience settings.
- **Power:** charge over USB-C, and supply 5 V / 1 A from the USB-A port.

## PC functions

- **USB connection:** USB-C appears as a serial COM port. Only one program should use that port at a time.
- **Computer control:** a PC can set the sweep, read S11 and S21, and collect more points by stitching several sweeps together.
- **NanoVNA-Saver:** connects to the COM port, shows live traces, places markers, and exports Touchstone or CSV files.
- **Screen capture:** copies the analyzer display to the PC.
- **Firmware update:** hold the middle button while powering on, then copy the firmware file to the USB drive that appears.

# NanoVNA-F V2

Notes and a live screen capture from a NanoVNA-F V2 vector network analyzer.

## Device

| Item | Value |
| --- | --- |
| Model | NanoVNA-F V2 |
| Firmware | 0.6.5 |
| Frequency range | 50 kHz to 3 GHz |
| USB identity | `0483:5740` |
| Ports | PORT1 (TX / S11), PORT2 (RX / S21) |

The analyzer sends a small RF signal from PORT1 and measures reflection (S11) and transmission (S21).

## Port use

- **PORT1 only:** antennas, SWR, impedance, open/short/load checks, cable length, TDR, and single-connector demo-board circuits.
- **PORT1 and PORT2:** cables, filters, attenuators, and other two-port measurements.

## Open-port capture

`nanovna_screen.png` is a USB screen capture taken with both RF ports open. S11 sits near 0 dB, the Smith marker is at the open side of the chart, and S21 is down at the isolation floor.

![Open-port sweep from 50 kHz to 3 GHz](nanovna_screen.png)

## Antenna SWR check

1. Set START and STOP to the antenna band.
2. Calibrate PORT1 with open, short, and load.
3. Display S11 as SWR.
4. Connect the antenna to PORT1 and leave PORT2 empty.
5. Read the lowest SWR and the frequency of that dip.

## Explanations

The measurement, port, calibration, and display explanations are in [EXPLANATIONS.md](EXPLANATIONS.md).

## Chat log

The conversation that produced these notes is in [CHAT.md](CHAT.md).

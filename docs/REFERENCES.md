# References — LAB 38 Mechatronics & Embedded Systems Engineering Lab

- Bolton, W. — *Mechatronics*: sensors (thermistor, RTD, bridge, load cell), encoders/stepper motion, and embedded measurement systems. Educational use; all parameters here are user inputs or labelled starting values.
- Horowitz, P. & Hill, W. — *The Art of Electronics*: ADC/DAC and sampling concepts, Wheatstone bridge (exact quarter-bridge relation x/(4+2x) vs linear approximation), linear/buck regulators, PWM drive basics.
- Kester, W. (Analog Devices application literature) — quantisation SNR 6.02N+1.76 dB (ideal, full-scale sine), SINAD/ENOB relation ENOB=(SINAD−1.76)/6.02, oversampling gain 10·log10(OSR) under white-noise/ideal-filter assumptions. All three are labelled ideal/approximate in the lab.
- Callendar–Van Dusen equation / IEC 60751 — Pt100 resistance R=100[1+AT+BT²] for T≥0 and with the C(T−100)T³ term for T<0, A=3.9083e-3, B=−5.775e-7, C=−4.183e-12. **Coefficients/concepts only** — this lab does not conform to IEC 60751 and does not claim to.
- Kalman, R. E. (1960) — "A New Approach to Linear Filtering and Prediction Problems": recursive predict/update implemented here in 1-D form (P←P+Q; K=P/(P+R); x←x+K(z−x); P←(1−K)P) with user-entered Q/R.
- UART/I2C/SPI/CAN frame timing: concepts only. I2C time is a labelled approximation (9 bits/byte with ACK + 2 START/STOP bits, no clock stretching/arbitration); SPI time 8·bytes/f is labelled ideal (no CS setup/hold or inter-byte gaps); UART throughput is frames/s with byte-equivalent = frames×dataBits/8; classic standard 11-bit CAN frame length 47+8n bits including IFS is a labelled approximation **before bit stuffing** (extended 29-bit frames are larger), with no error/retransmission frames. No protocol or EMC compliance is claimed.
- PWM current ripple ΔI=V·D(1−D)/(L·f) and switching loss P≈½·V·I·(tr+tf)·f: labelled ideal/approximate textbook relations (constant L, steady-state back-EMF E≈D·V, no winding resistance/switch drops; no conduction/recovery losses).

Developer: MURTAZA — المطور مرتضى / Developer Mortada.

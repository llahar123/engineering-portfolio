# Microscale Opto-Electronically Transduced Electrode (MOTE) for Neural Recording — ECE 4530

**Team:** Liam Lahar, Arielle Huang, Kailey Ye, Christina Huang, Isabel Chan

<br>

<a href="MOTE_Block_Diagram.png">
  <img src="MOTE_Block_Diagram.png" width="500">
</a>

*Fig. 1 — MOTE functional block diagram: differential amplifier → encoder/oscillator → pulse generator → PVLED interface → PVLED.*

<br>

This project is a recreation of the Molnar group's MOTE design [1], implementing a tetherless microscale opto-electronically transduced electrode (MOTE) CMOS integrated circuit that can be implanted in vivo for unconstrained, unhindered neural recording. As neural studies demand increasingly fine-grained detail, recording techniques must minimize invasiveness to preserve natural conditions — RF approaches are limited by inductive coil size, ultrasonic methods degrade in tissue, and optical imaging relying on fluorescence suffers from long acquisition times and scattering-limited resolution. The 2018 Molnar group PVLED MOTE addresses these setbacks with a design smaller than RF alternatives, transmitting optical data that is less sensitive to scattering and faster than fluorescence imaging. This work encapsulates that design process in Cadence Virtuoso, aiming for lower power consumption and noise than the original.

<br>

## Highlights

- **Signal chain:** a differential low-noise amplifier feeds an encoder/oscillator that embeds signal magnitude into pulse-position modulation (PPM), followed by a pulse generator that produces the PVLED interface's mode-switching control waveforms
- **PVLED interface:** toggles the photovoltaic LED between power-harvesting (PV) and light-emitting (LED) modes via power-gating and capacitor-switching control signals, so the same device both powers the chip and transmits data optically
- **Subthreshold design:** nearly all transistors are biased in subthreshold operation to meet the power budget, requiring careful trade-offs between gain, flicker noise, bandwidth, and pseudo-resistor-driven low-frequency pole placement
- **Performance:** 30dB gain from 9.8Hz–10.1kHz, 8.26µV RMS noise floor, 0.734µW LNA power consumption, and a 341.17µm × 59.45µm total footprint (well under the 500µm and 5µW specs)

<br>

## Amplifier Design

<a href="MOTE_Amplifier_Schematic.png">
  <img src="MOTE_Amplifier_Schematic.png" width="500">
</a>

*Fig. 2 — Startup/pseudo-resistor biasing (left) and the low-noise amplifier with high-pass, low-pass, and common-mode feedback (right).*

<br>

## Final Layout

<a href="MOTE_Final_Layout.png">
  <img src="MOTE_Final_Layout.png" width="500">
</a>

*Fig. 3 — Full chip layout by block: amplifier, encoder/oscillator, pulse generator, and PVLED interface (341.17µm × 59.45µm, 1.179µW total).*

<br>

## Resources

**[View the full project report →](./MOTE_Report.pdf)** · **[View the presentation →](./MOTE_Presentation.pdf)**

<br>

## References

[1] S. Lee, A. J. Cortese, A. Gandhi, E. R. Agger, P. L. McEuen, and A. C. Molnar, "A 250 µm × 57 µm Microscale Opto-Electronically Transduced Electrodes (MOTEs) for Neural Recording," *IEEE Transactions on Biomedical Circuits and Systems*, vol. 12, no. 6, pp. 1256–1266, Dec. 2018.

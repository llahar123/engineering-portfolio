# Airdrum Kit — ECE 4760: Designing with Microcontrollers (Fall 2025)

**Team:** Liam Lahar, Christina Huang, Alex Baker

<a href="Airdrum_preview.jpg">
  <img src="Airdrum_preview.jpg" width="500">
</a>

Final project for Cornell's ECE 4760 (Designing with Microcontrollers): a pair of motion-sensing electronic drumsticks that let a user play a full drum kit, piano, sound-effect board, or drum solo track in mid-air. Each drumstick is a 3D-printed, hollow-shell enclosure housing a 9-DOF IMU (BNO085) tracking full yaw/pitch/roll orientation via quaternion sensor fusion.

- **Hit detection & sound selection:** pitch threshold triggers a "strike," while the yaw angle at the moment of the hit selects which drum/note plays, emulating the spatial layout of a real kit.
- **Velocity-sensitive volume:** angular velocity of the strike (from successive pitch samples) is mapped through a fitted inverse-sigmoid curve to a natural-feeling volume response.
- **Gesture-based mode switching:** a twist of the wrist (roll) cycles between four sound libraries (Drum Kit, Piano, Special Effects, Drum Solo), debounced with a small state machine.
- **Recalibration:** a button on each stick re-zeros the yaw/pitch/roll origin so the "kit" can be reoriented to the player's stance on the fly.
- **Hardware:** two independent Raspberry Pi Pico (RP2040) microcontrollers, one per stick, each driving a DFPlayer Mini MP3 module and speaker over UART; firmware written in C using protothreads for concurrent IMU polling, hit detection, mode switching, and button handling.

## Demo Video

[![Airdrum Kit demo video](https://img.youtube.com/vi/zrTrFg73C7o/hqdefault.jpg)](https://www.youtube.com/watch?v=zrTrFg73C7o)

**[View the full project write-up →](https://ece4760.github.io/Projects/Fall2025/ch2233_ljl97_amb663/index.html)**

The site includes the complete technical report (math derivations, hardware schematic, bill of materials, results/testing) and full commented C source listing.

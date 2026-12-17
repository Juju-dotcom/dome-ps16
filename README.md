# Dome PS-16

**A low-cost LED dome that turns real objects into relightable 3D models.**

**[Technical paper (PDF)](https://juju-dotcom.github.io/dome-ps16/paper/Dome_PS16_technical_paper.pdf)** · **[Interactive 3D build guide](https://juju-dotcom.github.io/dome-ps16/docs/build_guide/)**

https://github.com/user-attachments/assets/494b2306-2f13-4a4d-8374-2b155fa25d78

## What it does

- **Captures** an object under 16 lights and from 36 turntable angles, with one command or one button.
- **Reconstructs** a complete textured mesh with multi-view photometric stereo (SDM-UniPS for normals and colour, RNb-NeuS2 for the surface).
- **Separates colour from lighting**, so the model can be relit in any 3D scene, game engine or XR app.

I designed, 3D printed, wired and paid for it myself during my master's at Polytechnique Montréal (fall 2026).

## Technical paper

<a href="https://juju-dotcom.github.io/dome-ps16/paper/Dome_PS16_technical_paper.pdf"><img src="media/paper_page1.png" width="280" align="right" alt="First page of the technical paper"></a>

**[3D Reconstruction by Multi-View Photometric Stereo with a Custom-Built LED Dome](https://juju-dotcom.github.io/dome-ps16/paper/Dome_PS16_technical_paper.pdf)**<br>
Justin Desrochers, Polytechnique Montréal, 2026 · [PDF](https://juju-dotcom.github.io/dome-ps16/paper/Dome_PS16_technical_paper.pdf) · [LaTeX source](paper/main.tex)

**Abstract.** In this project I built a low-cost LED dome for multi-view photometric stereo. I designed it, 3D printed it, wired it and assembled it myself from scratch. The dome has 16 calibrated LEDs, an industrial camera and a motorized turntable, and everything is controlled by one microcontroller. A full scan, under every light and for every angle of the turntable, is launched with a single command from the computer. To know where the camera is, I glued the object on a checkerboard, and then all the images are fused in one textured mesh with a neural photometric stereo network and a neural signed distance surface. On a chess knight of 40 mm, the final model matches the real dimensions to about 2% and it agrees with the input silhouettes with a median IoU of 0.971. The motivation is to reduce the domain gap between synthetic training data and real images, by capturing real objects instead of modelling them by hand.

<br clear="right">

## Results

![Reconstructed chess knight, rendered in Houdini](media/knight_render.jpg)

| Measure | Result |
|---|---|
| Knight height, model vs real (40 mm) | +0.87 mm (2.2 %) |
| Outline agreement with the photos (IoU) | 0.971 (median) |
| Camera calibration, reprojection error | 0.10 px (median) |
| Turntable repeatability | 0.047° per step |

The calibration, the failed attempts and the limits are explained in the [technical paper](https://juju-dotcom.github.io/dome-ps16/paper/Dome_PS16_technical_paper.pdf).

## Hardware

<img src="media/dome.jpg" width="420" alt="The assembled dome">

- **Dome**: 2V geodesic shell, 300 mm radius, 40 panels printed in black ASA.
- **Lights**: 16 Luxeon LEDs on three rings, driven by an LM317 constant-current source (about 320 mA), one LED on at a time.
- **Camera**: LUCID Triton TRI050S-CC, 5 MP raw, with a 25 mm Fujinon lens. Field of view about 14 × 12 cm.
- **Turntable**: 160 mm plate, NEMA 17 + TMC2209, 10° per step.
- **Controller**: Arduino Mega with an OLED screen and three buttons.

## Build your own

1. Print the parts listed in [hardware/README.md](hardware/README.md).
2. Buy the parts in the [bill of materials](docs/bill_of_materials.md).
3. Follow the [interactive build guide](https://juju-dotcom.github.io/dome-ps16/docs/build_guide/) (or the Markdown version in [docs/](docs/)).
4. Flash [firmware/dome_ps16](firmware/dome_ps16/) with the Arduino IDE (libraries: AccelStepper, Adafruit NeoPixel, U8g2).

<details>
<summary>Firmware commands (USB serial, 115200 baud)</summary>

| Command | What it does |
|---|---|
| `STATUS` | prints the current state |
| `LED <1-16>` | turns on one LED (auto off after 10 s) |
| `SEQ <exposure_ms> [wait_ms]` | runs the 16 LEDs with a camera trigger for each |
| `HOME` | finds the turntable zero |
| `ROT <deg>` / `GOTO <deg>` | relative / absolute turntable move |
| `OFF` | stops everything |

</details>

## Repository

```
docs/       build guide (interactive 3D version, Markdown sections, wiring)
hardware/   printable STL files, print settings, base board template, parts list
firmware/   Arduino sketch
paper/      technical paper (PDF and LaTeX source)
media/      photos and renders
```

## Citation

```bibtex
@techreport{desrochers2026domeps16,
  author      = {Justin Desrochers},
  title       = "{3D} Reconstruction by Multi-View Photometric Stereo with a Custom-Built {LED} Dome",
  institution = {Polytechnique Montr{\'e}al},
  type        = {Technical report},
  year        = {2026}
}
```

## Author

Justin Desrochers · [LinkedIn](https://www.linkedin.com/in/justin-desrochers/)
Thanks to Léane Tremblay for her help with the electronics.

MIT License, see [LICENSE](LICENSE).

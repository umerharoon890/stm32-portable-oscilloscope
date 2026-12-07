# STM32 portable oscilloscope

I built a handheld waveform display around the STM32F746G Discovery board’s Cortex-M7 and integrated LCD. The lab report describes feeding sine, square and triangle signals into the prototype and checking the displayed traces against a bench oscilloscope.

![Waveform and controls on the prototype display, from my lab report](docs/media/captured-waveform.jpg)

[Recovered C source](Core/Src/) · [CubeMX configuration](STM32F746G_DISCO.ioc) · [How acquisition and display work](docs/design.md) · [Prototype photos](docs/gallery.md)

**Source status: partial firmware archive.** The five recovered files contain board initialization, interrupt handlers and the CubeMX configuration. They do not include the oscilloscope’s ADC acquisition application, TouchGFX screens, or a complete buildable CubeIDE workspace. The photographs and report document the project separately from what can be rebuilt from this snapshot.

## From analog input to screen

My acquisition design uses a 12-bit ADC streaming samples into a circular DMA buffer, mapping voltage to screen height, optionally aligning the trace at a threshold crossing, and joining consecutive points on the LCD. The report describes sine-wave tests from a few hertz up to 1 kHz. No raw frequency sweep or calibration dataset was included. See [the original algorithm and source excerpts](docs/design.md) for the distinction between reported behavior and recovered code.

I designed the input conditioning circuit and configured the ADC and DMA for acquisition. The [board and waveform photos](docs/gallery.md) show the display used on the bench.

## Opening the snapshot

Open [STM32F746G_DISCO.ioc](STM32F746G_DISCO.ioc) in STM32CubeMX to inspect the configuration. The file names CubeMX **6.9.1**, STM32CubeF7 **1.17.1**, TouchGFX **4.22.1** and the **STM32CubeIDE** toolchain. If regenerating files, use a copy: regeneration can replace user code. It can recreate basic scaffolding but cannot recover the missing acquisition or GUI logic. A native build or hardware flash is not available from these files alone.

## Coursework

Muhammad Umer Haroon · Embedded Systems Design (EE-423), NUST.

Portfolio editions: [Technical report](docs/coursework/report.pdf) · [Presentation](docs/coursework/presentation.pdf) · [Project proposal](docs/coursework/proposal.pdf)

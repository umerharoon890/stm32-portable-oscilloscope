# From a voltage sample to a pixel

[Back to the project](../README.md)

## The algorithm recorded by the team

The team's algorithm document says the prototype responded on Arduino-header **A1**. It describes a 12-bit sample range (0–4095), circular DMA, an optional rising/falling trigger and line segments drawn between successive samples. Its pseudocode, transcribed from the project archive, is reproduced below. It describes the application; it is not recovered C firmware.

```text
Input: analog input signal Vin on selected ADC channel
Parameters: buffer size N, volts/div scale, time/div scale, optional trigger settings
Output: real-time waveform plotted on LCD
1: Initialize MCU, clocks, GPIO
2: Initialize LCD rendering (framebuffer/LTDC or TouchGFX)
3: Configure ADC for continuous conversion on selected channel
4: Configure DMA in circular mode with buffer adc_buf[N]
5: Start ADC + DMA
6: loop forever:
7:     samples ← copy/read latest adc_buf[N]
8:     if TriggerMode enabled:
9:         k ← find first index where samples cross TriggerLevel with TriggerSlope
10:        samples ← samples[k ... k+N-1] (wrap if needed)
11:    for i = 0 to N-1:
12:        x[i] ← map(i, 0..N-1 → plot_left..plot_right)  (time scale)
13:        y[i] ← map(samples[i], 0..4095 → plot_bottom..plot_top) (volts scale)
14:    Clear plot area on LCD
15:    for i = 0 to N-2:
16:        DrawLine(x[i], y[i], x[i+1], y[i+1])
17:    Refresh/Update LCD
18: end loop
```

## What is present in C

In [main.c](../Core/Src/main.c), the LTDC layer is set to the LCD dimensions and an RGB565 pixel format:

```c
pLayerCfg.WindowX0 = 0;
pLayerCfg.WindowX1 = 480;
pLayerCfg.WindowY0 = 0;
pLayerCfg.WindowY1 = 272;
pLayerCfg.PixelFormat = LTDC_PIXEL_FORMAT_RGB565;
```

The frame buffer starts at 0xC0000000. The code also initializes SDRAM, QSPI memory-mapped flash, DMA2D graphics and the RTOS. DMA2D handles display operations; it does not demonstrate ADC DMA acquisition. The [interrupt handlers](../Core/Src/stm32f7xx_it.c) dispatch the graphics and timer interrupts, and the [MSP code](../Core/Src/stm32f7xx_hal_msp.c) sets up peripheral clocks, pins and interrupts. [main.h](../Core/Inc/main.h) defines board signals.

The report and presentation describe sampling and measurement features. The actual recovered `.ioc` peripheral list contains no ADC, and the saved C files contain no `HAL_ADC_Start_DMA` call or conversion callback. The presentation’s code slide contains illustrative fragments, including:

```c
HAL_ADC_Start_DMA(&hadc1, (uint32_t*)adc_buf, ADC_BUF_SIZE);
```

That line is transcribed from the slides, **not** from the recovered main.c. The slides also list a two-input, 1 MS/s-per-channel target; the partial source and the report's test material do not independently verify it as measured throughput.

## What would complete the firmware

The archive provides five text exports recovered from Word. Only the document heading and Word's nonbreaking indentation spaces were removed. The filenames and directory placement were restored, including the CubeMX filename declared inside the configuration. The missing parts include the actual ADC acquisition and trigger logic, the GUI model/presenter/screens, the implementation of `videoTaskFunc`, the generated middleware and drivers, startup/linker files and the complete project/build metadata. The committed files were checked against all five original text exports; no replacement implementation was invented.

## Sources

The proposal says it builds on an existing design. The presentation references STMicroelectronics' [Discovery kit manual](https://www.st.com/resource/en/user_manual/um1907-discovery-kit-for-stm32f7-series-with-stm32f746ng-mcu-stmicroelectronics.pdf) and [Ahmed Abd-ElFattah's oscilloscope/function generator](https://github.com/AhmedAbd-ElFattah/Oscilloscope-with-Function-generator). The latter is a cited reference, not a substitute for the missing firmware. Vendor-generated scaffolding and referenced libraries are identified separately from the team's contributions.

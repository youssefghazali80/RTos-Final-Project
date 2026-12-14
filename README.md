# FreeRTOS Dual-Seat Heater Controller

A real-time embedded C exercise for independent driver and passenger seat-heater control on the TI Tiva C TM4C123GH6PM (ARM Cortex-M4F).

The project demonstrates task scheduling, interrupt-driven input, synchronization, ADC sensor acquisition, LED indicators, UART status output and diagnostic recording using FreeRTOS Kernel V10.5.1. The LEDs and simulated sensor inputs represent an educational prototype; it is not a production or safety-certified vehicle heater controller.

## Hardware demonstration

![TI Tiva C hardware prototype and live UART status for driver and passenger seat heaters](media/hardware-demonstration.png)

The original physical prototype shows the Tiva C board, breadboard inputs and LED indicators alongside its UART terminal. In this example, the driver has a temperature reading of 15 and a requested heating level of 30, producing a HIGH-intensity status; the passenger has a reading of 5 and a requested level of 0, producing a NO-intensity status. The LEDs represent heater commands rather than actual powered automotive seat heaters.

## Software architecture

~~~mermaid
flowchart TD
    B["Button interrupts"] --> E["FreeRTOS event group"]
    E --> I["Driver / passenger input tasks"]
    I --> S["Requested heat levels"]
    A["ADC sensor task"] --> T["Temperature readings"]
    S --> H["Driver / passenger LED tasks"]
    T --> H
    H --> L["LED indicators"]
    S --> U["UART status task"]
    T --> U
    E --> D["Diagnostics task"]
    H --> E
~~~

The application creates mutexes for shared heat-level, sensor and heater-state data. Event-group bits coordinate button events, diagnostic input changes and sensor failures.

## Tasks

The priorities below are the values in `main.c` (higher number means higher FreeRTOS task priority).

| FreeRTOS task | Priority | Role |
| --- | ---: | --- |
| Driver input | 5 | Waits on driver button event bits and updates requested heat level. |
| Passenger input | 5 | Waits on passenger button event bits and updates requested heat level. |
| Diagnostics | 5 | Waits on diagnostic events and records diagnostic information in memory. |
| Display status | 4 | Sends seat status and temperature via UART. |
| Sensor readings | 3 | Acquires ADC readings with a 1,000 ms periodic delay. |
| Driver LEDs | 2 | Updates driver heater-state indicators based on requested and sensed temperatures. |
| Passenger LEDs | 2 | Updates passenger heater-state indicators based on requested and sensed temperatures. |

The configured heat levels in [dataTypes.h](dataTypes.h) are OFF, LOW (25), MEDIUM (30) and HIGH (35). See [sensors.h](sensors.h), [buttons.h](buttons.h) and [leds.h](leds.h) for source definitions. The sensor-valid-range definitions are 5–40 in the prototype's scaled reading units. Check the original hardware configuration before connecting a board.

## Repository layout

| Path | Description |
| --- | --- |
| [main.c](main.c) | Creates synchronization objects, initializes peripherals, creates tasks and starts the scheduler. |
| [STasks.c](STasks.c), [STasks.h](STasks.h) | Application tasks. |
| [adc.c](adc.c), [buttons.c](buttons.c) | ADC acquisition and button interrupt handling. |
| [MCAL/](MCAL/) | GPIO, general-purpose timer and UART drivers, device register definitions. |
| [Common/](Common/) | Shared types. |
| [FreeRTOS/](FreeRTOS/) | Vendored FreeRTOS Kernel V10.5.1 and original license. |
| [FreeRTOSConfig.h](FreeRTOSConfig.h) | Application kernel configuration (16 MHz configured clock, 100 Hz tick, preemption and time slicing). |
| [targetConfigs/](targetConfigs/) | CCS target configuration. |
| [media/](media/) | Original hardware demonstration image. |
| [tm4c123gh6pm.cmd](tm4c123gh6pm.cmd), [startup file](tm4c123gh6pm_startup_ccs.c) | Linker configuration and startup/interrupt table. |

## Building

The [original generated build recipe](Debug/makefile) references CCS 12.7, TI ARM compiler 20.2.7.LTS, the CCS Cortex-M4F FreeRTOS port, and `heap_1.c`.

For a fresh build, create/configure a CCS project for TM4C123GH6PM; use the application sources, MCU driver sources, vendored FreeRTOS sources listed in the original build recipe, corresponding include directories, startup file and linker command file. Include paths in the legacy generated `Debug/*.mk` files are machine-specific; regenerate using your installation and verify the resulting source list. Complete CCS project metadata is not committed. The original firmware image and recipes remain available, but a fresh build has not been verified.

The FreeRTOS kernel's original [MIT license](FreeRTOS/License/license.txt) and source notices are retained; this does not assert a new license for the entire application.

## Verification status

The hardware image documents the original educational prototype. No new firmware build, physical hardware test or independent performance measurement was performed for this documentation update. Intermediate build products are excluded while build recipes and the existing firmware image are kept. Future work should validate task stack sizes, ADC completion handling, diagnostic event behavior, runtime measurements and fault handling on the target hardware.

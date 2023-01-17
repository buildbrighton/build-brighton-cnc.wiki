## Specifications

| Specification      | Value              |
|--------------------|--------------------|
| Manufacturer       | Isel               |
| Model              | GFM4433            |
| Number of axes     | 3                  |
| Spindle controller | Huanyang HY02D223B |

### Z axis stepper
| Specification    | Value                 |
|------------------|-----------------------|
| Model            | Nanotec 4T5618M3300-A |
| Max Current      | 3A                    |
| Degrees per step | 1.8                   |

## Original Control Board
The original controller in the CNC machine was an ISEL IMC4. This controller required the use of a specific (and old) version of [Galaad](http://www.galaad.net/home-eng.html) in order to control the machine.

Somebody on a forum [reverse engineered the control board](https://www.mikrocontroller.net/topic/367459), which has provided a very useful schematic that has aided the refitting of the machine.

![IMC4 Controller Schematic](https://raw.githubusercontent.com/buildbrighton/build-brighton-cnc/main/images/original_controller_schematic.png)

## Axis connections
The stepper motors and end stop switches for each axis are connected to the main board via a cable with a DB-9 connector.
The pinouts were derived from the above schematic.
*Note*: This still needs to be tested, so is not guaranteed to be 100% correct.

| Pin number | Connection     |
|------------|----------------|
| 1          | Motor Phase A+ |
| 2          | Motor Phase A- |
| 3          | Motor Phase B+ |
| 4          | Motor Phase B- |
| 5          | Limit V+       |
| 6          | N/C            |
| 7          | Limit Switch   |
| 8          | N/C            |
| 9          | Limit Switch   |

## New Control Hardware
The new CNC controller consists of the following hardware:

* An [MKS DLC32](https://github.com/makerbase-mks/MKS-DLC32) ESP32-based controller board running the [FluidNC](https://github.com/bdring/FluidNC) firmware
* A 600W 36V switching power supply
* 3 x DM556 (clone) stepper driver modules
* A TTL to RS485 module for driving the spindle controller

![IMC4 Controller Schematic](https://raw.githubusercontent.com/buildbrighton/build-brighton-cnc/main/images/dlc32_sch.pdf)

### RS485 modification

A set of leads have been soldered directly to the ESP32 module, which utilise 2 unused UART pins (marked pin 17 and 18 on the DLC32 schematic). These leads will be connected to an RS485 controller module, which we will use to control the spindle.
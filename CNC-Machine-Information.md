## Specifications

| Specification      | Value              |
|--------------------|--------------------|
| Manufacturer       | Isel               |
| Model              | GFM4433            |
| Number of axes     | 3                  |
| Spindle controller | Huanyang HY02D223B |

## Axis connections
The stepper motors and end stop switches for each axis are connected to the main board via a cable with a DB-9 connector.
The pinouts were derived from [the schematic at this website](https://www.mikrocontroller.net/topic/367459) that was reverse engineered from the CNC Machine's original controller board.
Note: These still need to be tested, so are not guaranteed to be 100% correct.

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

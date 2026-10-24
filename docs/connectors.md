# Programming / debug connections (ANDRTF3/MD board)

Two PCB layouts are known. They ran the byte-identical original firmware, so the MCU pins are the
same; only the place where SWD and the debug UART come out differs.

| | Production board | Board with socket |
|---|---|---|
| Debug connection | bare 2x3 SMD pads next to the 3 mm hole | 2x4 female socket next to the MCU |
| Seen on | spare unit | first bench unit (`photos/back-mcu-swd-header.jpg`), possibly a display or other variant |

## Production board: 2x3 SMD pads
Measured by hand on 2026-10-26, on the MCU side of the board. View: MCU at the top, the long edge of the
10 x 23.5 mm cutout on the right. Not verified pad by pad, so check with a multimeter first.

```
       MCU
 SWDIO   VSS   CLK  | long edge
 PC12    VDD   NC   | of the cutout
```

| | |
|---|---|
| Pad size | 0.75 x 1.25 mm |
| Pad pitch | 1.0 mm within a row above, 2.25 mm between the two rows above (centre to centre) |
| To the long cutout edge | 9.5 mm from the edge to the near pad edge of CLK / NC |
| To the short cutout edge | 6 mm from the edge to the near pad edge of PC12 / VDD / NC (the short edge 7.5 mm from the hole) |
| 3 mm mounting hole | 19.5 mm from the long edge; 16 mm and 7.5 mm from the two short edges |

PC12 is the debug UART TX, 3.3 V, 115200 8N1. The pitch is too fine for standard headers: use pogo pins
or thin soldered wires. A 2x3 1.0 mm SMD socket may fit, but its footprint has not been checked.
Another small 2x4 pad field near the cutout corner is not this connection.

## Board with socket: 2x4 female header (next to the MCU) - SWD + debug UART
Determined by continuity test on 2026-10-24 (TX = PC12 confirmed by the working debug log). Orientation: board back side, MCU on the left,
2x4 header to the right of the MCU, as in `photos/back-mcu-swd-header.jpg`.
Rows are counted from the top, `x` = not connected / not identified.

```
          left    right
 row 1    VDD     x
 row 2    x       SWDIO   (PA13, pin 46)
 row 3    TX      SWCLK   (PA14, pin 49)
 row 4    VSS     x
```

| Header | Signal | MCU | ST-LINK | Notes |
|---|---|---|---|---|
| row 1 left | VDD 3.3 V | 1/19/32/64 | 3.3V / VAPP | power the sensor from its own supply; do not feed 3.3 V from the probe while it is powered |
| row 2 right | SWDIO | PA13, 46 | SWDIO | |
| row 3 right | SWCLK | PA14, 49 | SWCLK | |
| row 4 left | VSS / GND | 18/31/47/63 | GND | |
| row 3 left | TX | PC12, 53 | - | debug UART, 3.3 V, 115200 8N1, to the RX input of a USB-serial adapter |

The same header viewed with the MCU marking readable (the table above rotated by 180 degrees):

```
 1 x       2 VSS
 3 SWCLK   4 TX (PC12)
 5 SWDIO   6 x
 7 x       8 VDD
```

## Board with socket: 2x5 SMD pad array (no header fitted)

```
          left    right
 row 1    x       x
 row 2    x       x
 row 3    x       x
 row 4    x       x
 row 5    RST     x
```

| Pad | Signal | MCU | ST-LINK |
|---|---|---|---|
| row 5 left | NRST | pin 7 | RST |

NRST is not needed: a plain SWD connect works with the original firmware and the open firmware
(neither remaps PA13/PA14). It is only needed for connect-under-reset if the SWD pins
are ever reconfigured.

## Not routed out (board with socket)
- BOOT0 (pin 60) is not on either connector and is not needed for SWD.
- SWO is not available: PB3 is the RS485 driver-enable (USART1 DE).

## Minimal wiring
- **SWD (flash/dump):** SWDIO, SWCLK, GND, VDD (sense). Power the sensor from its own supply.
- **Debug log:** TX + GND to a 3.3 V USB-serial adapter, `tools/uartlog.py /dev/ttyUSBx 115200 log.txt`.

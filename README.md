# AWR2944 77 GHz Radar Board

A custom carrier board for the TI AWR2944 77 GHz automotive radar chip. Four transmit, four receive MIMO at 77 GHz, antenna array geometry matched to the chip phase centres, Rogers low loss laminate, power sequenced in hardware per the TI data sheet, CAN FD and Ethernet to the host.

Read `CASE_STUDY.pdf` first for the engineering write up.

## What it solves

The project sits in automotive corner radar and advanced driver assistance. A vehicle integrator building blind spot detection or rear cross traffic alert needs a 77 GHz radar with enough resolution in azimuth to separate two cars in the next lane. The AWR2944 is the right chip for that job. The chip is not the hard part, the hard part is the antenna array geometry and the substrate. The patch element spacing has to match the chip phase centres or the angle of arrival calc lands in the wrong bin, the substrate has to be a Rogers low loss laminate because FR4 is too lossy at 77 GHz, and the power has to come up in the sequence the data sheet wants or the chip latches into a fault state. This board does all of that and exposes CAN FD and Ethernet to the host so the vehicle integrator can drop it onto either bus.

## Files

| File | What it is |
|---|---|
| `SCH_Schematic1_2026-06-17.pdf` | Schematic. |
| `PCB_PCB1_2026-06-17.pdf` | PCB artwork. |
| `Visuals/` | Renders and screenshots used in the case study. |

## Stack

TI AWR2944, EasyEDA Pro for schematic and PCB, Rogers low loss laminate, CAN FD and Ethernet host interfaces.

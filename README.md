# Salt Reactor

A custom saltwater-powered experimental energy project, inspired by the Iron Man Mark I Arc Reactor.

The project explores using electrochemical cells to generate electricity, alongside a custom PCB and a 3D-printed enclosure.

## About

The current design uses three magnesium-carbon electrochemical cells connected in series.

The planned system includes:

- Three electrochemical cells
- A voltage boost converter
- Custom-designed PCB
- LED indicator with a switch
- Custom 3D-printed enclosure

The estimated cell output is around 3V under load. This has not yet been experimentally verified.

## Files

| File                                                  | Description             |
| ----------------------------------------------------- | ----------------------- |
| `BOM.csv`                                             | Bill of Materials       |
| `Journal.md`                                          | Development journal     |
| `salt_reactor.3mf`                                    | 3D model for printing   |
| `salt_reactor_CAD.stl`                                | STL model               |
| `salt_reactor_CAD_step.step`                          | STEP model              |
| `wiring_diagram.drawio (1).png`                       | Wiring diagram          |
| `Gerber_Salt-reactor_PCB_Salt-reactor_2026-12-26.zip` | PCB manufacturing files |

## Design

### Enclosure

Designed in Fusion 360. The enclosure is based on the Mark I Arc Reactor, with space for the cells and electronics.

### PCB

Designed in EasyEDA. The PCB went through DRC verification with zero reported errors.

### Power

The cells are intended to supply power to a boost converter, which will provide a higher output voltage.

## Project Cost

Estimated total: **₩76,105 KRW**

See `BOM.csv` for the full component list and prices.

## Safety

This is an experimental project, not a certified battery or power bank. The enclosure must not be airtight because the electrochemical reaction can produce hydrogen gas. Any physical testing requires proper ventilation, suitable safety precautions, and adult supervision.

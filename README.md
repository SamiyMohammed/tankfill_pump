# tankfill_pump

A PLC ladder logic project for controlling a pump in a tank-fill process, built in OpenPLC Editor.

## What it does

- **Start** turns the pump on. A seal-in holds it running after the start button is released.
- **Stop** turns the pump off. It's a normally closed contact, so a broken wire fails safe.
- **E-stop** cuts power to the pump and keeps it off until released. It's also normally closed.

## Ladder logic

![Ladder logic](rung.png)

## Inputs and outputs

| Name | Class | Type | Purpose |
|---|---|---|---|
| start | Input | BOOL | Starts the pump |
| stop | Input | BOOL | Stops the pump |
| estop | Input | BOOL | Emergency stop |
| levellow | Input | BOOL | Low level sensor (reserved for fill logic) |
| levelhigh | Input | BOOL | High level sensor (reserved for fill logic) |
| pumprun | Output | BOOL | Drives the pump |
| faultlight | Output | BOOL | Fault indicator (reserved for future logic) |

## How it was tested

Using the OpenPLC simulator and debugger, with inputs forced to TRUE and FALSE:

1. Forced `start` TRUE, and `pumprun` energized.
2. Released `start`, and `pumprun` stayed on through the seal-in.
3. Forced `stop` TRUE, and `pumprun` turned off.
4. Released `stop`, and the pump stayed off.
5. Forced `estop` TRUE while `start` was pressed, and the pump stayed off.

## Files

- **project.json**: the OpenPLC project file. Open it in OpenPLC Editor to view and run the ladder logic.
- **rung.png**: a screenshot of the ladder logic.

## What I'd change for a real tank

- Add level logic: start on `levellow`, stop on `levelhigh`, and use `faultlight` for alarms.
- Add a timer fault if the pump runs without the level rising.
- Connect physical inputs and outputs, and assign their addresses.
- Use a hardware-rated E-stop wired to cut power directly, not only as a software input.

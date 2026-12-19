# Electrochemical Cell Test Bench (LabVIEW, NI-DAQmx)

Monitors two electrochemical cells side by side, runs the peristaltic pump that feeds them, watches three thermocouples and logs everything to TDMS for long tests.

![Front panel](docs/images/front-panel.png)

## What it does

- **Cell voltages:** measures the full cell voltage and the anode voltage of each cell, and calculates the cathode voltage from the two
- **Cell currents:** reads both cell currents through 249 ohm shunt resistors
- **Temperature:** reads three thermocouples from a second DAQ device
- **Pump control:** on/off and direction over digital lines, and speed from 0 to 600 rpm as a 0 to 5 V analog output
- **Logging:** writes a time-stamped row of every voltage, current and temperature to TDMS at the interval the operator picks
- **Temperature alarm:** warns when thermocouple 1 drops below 25 degrees, and repeats the reminder after a set number of minutes if the problem remains

## Architecture

- One continuous loop handles acquisition, display and logging
- An event-driven loop handles the pump, so pump commands never wait for the acquisition
- A separate event-driven loop handles the alarm dialog, so an open dialog never stops the logging

![Block diagram](docs/images/block-diagram.png)

## Hardware

- NI USB-6212 for cell voltages, cell currents and pump control
- NI cDAQ with a thermocouple module
- Peristaltic pump with analog speed and digital start and direction inputs

The wiring table is written at the top of the block diagram.

## How to run

Install NI-DAQmx, open `Cell_Test_Bench.vi`, select your channels on the panel and run. The VI asks for the name of the log file when it starts.

Saved in LabVIEW 2021.

---
Developed by **Saad Khan**, Certified LabVIEW Developer. Client work shared with permission; client details have been removed.

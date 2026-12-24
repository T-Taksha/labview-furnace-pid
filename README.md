# Furnace Temperature Control with PID in LabVIEW

How does a simulated furnace respond when the target temperature changes? I built a discrete PID controller in LabVIEW to explore that question. The front panel lets you change the setpoint, tune three gains and adjust heat loss while watching the temperature trace.

[Open the VI](src/Furnace%20Temperature%20Control.vi) · [Inspect the wiring](docs/images/block-diagram.webp) · [Compare five runs](#five-setpoint-tests)

![LabVIEW front panel showing a rise from near zero, overshoot and damped oscillations at a 200 °C setpoint](docs/images/response-200C.webp)

*At a 200 °C target, the temperature rises above the target and then oscillates with decreasing amplitude. The panel reads 194.609 °C at capture.*

## Run the simulation

1. Download and extract the repository. Open **Furnace Temperature Control.vi** in a compatible NI LabVIEW development environment. No physical furnace or data acquisition device is required.
2. For a first run, set **Setpoint** to **200 °C**, **Kp** to **5**, **Ki** to **2**, **Kd** to **0.6** and **Heat Loss Constant** to **1**.
3. Click **Run**. Watch **Current Temperature**, **Heater Power** and the waveform chart.
4. Change the setpoint while the VI runs to observe a step response. Use **Stop** on the panel to end the loop.

Starting the VI initializes temperature to 25 °C. Changing the setpoint mid-run retains the controller state, so a fresh start can produce a different trace from the examples.

## Inside the control loop

![While loop with shift registers for temperature, integral contribution and previous error](docs/images/block-diagram.webp)

The VI uses arithmetic blocks and three shift registers. Each iteration compares the setpoint with the previous temperature, calculates a heater command and updates the simulated furnace. The chart displays the resulting temperature history.

| Term | Role in this VI |
| --- | --- |
| Proportional | Responds to the current temperature error. |
| Integral | Accumulates the gain-weighted error over successive iterations. |
| Derivative | Responds to the change in error, including sudden setpoint changes. |
| Heat loss | Subtracts a term proportional to the current temperature from the heater command. |

[See the update equations and a controlled tuning experiment](docs/control-loop.md)

## Five setpoint tests

Select a target to open its original front-panel capture. All five use a heat loss constant of 1. Error is the target minus the displayed temperature.

| Target (°C) | Kp | Ki | Kd | Temperature (°C) | Error (°C) | Heater command |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [50](docs/images/response-050C.webp) | 2 | 1 | 0.2 | 65.8264 | −15.8264 | 59.9005 |
| [100](docs/images/response-100C.webp) | 1 | 1 | 0.2 | 111.501 | −11.501 | 100.745 |
| [150](docs/images/response-150C.webp) | 4 | 1 | 0.3 | 158.023 | −8.023 | 153.481 |
| [200](docs/images/response-200C.webp) | 5 | 2 | 0.6 | 194.609 | +5.391 | 235.558 |
| [250](docs/images/response-250C.webp) | 4 | 1 | 0.3 | 238.829 | +11.171 | 240.967 |

### Same gains, opposite directions

| Cooling toward 150 °C | Heating toward 250 °C |
| --- | --- |
| ![Temperature falling from about 200 °C](docs/images/response-150C.webp) | ![Temperature rising from about 100 °C](docs/images/response-250C.webp) |

Both runs use **Kp = 4, Ki = 1, Kd = 0.3**. The cooling trace starts near 200 °C and the heating trace starts near 100 °C. Both show residual oscillations. The different step sizes and starting conditions prevent a direct comparison of settling times.

The table records individual readings. Measuring steady-state error, peak overshoot or settling time reliably would require time-series data and a defined test procedure.

## Scope

This educational simulation uses a simplified heat-loss model. Heater Power is an uncalibrated model command. The diagram shows no actuator limits or independent overtemperature protection. Keep the VI in simulation.

**Author** · Taksha Tangudu · Robotics and Artificial Intelligence, Bangalore Institute of Technology

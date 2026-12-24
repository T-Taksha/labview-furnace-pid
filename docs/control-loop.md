# Discrete PID and furnace model

[Project overview](../README.md) · [Full block diagram](images/block-diagram.webp)

The diagram uses a fixed numerical step of 0.1 s and a 100 ms wait inside the While Loop. Actual execution timing can vary. The chart does not establish elapsed seconds from its horizontal labels alone.

## One loop iteration

Start with temperature T = 25 °C, integral contribution I = 0 and previous error = 0. Let r be the target and k the heat loss constant.

```text
dt       = 0.1
error    = r - T
P        = Kp * error
I        = I + Ki * error * dt
D        = Kd * (error - previous_error) / dt
power    = P + I + D
net_heat = power - k * T
T_next   = T + net_heat * dt
```

The right shift registers carry T_next, the updated I and the current error into the next iteration. The indicator shows T_next, while the power calculation uses T.

## Worked first iteration

For a fresh start at 25 °C with a 50 °C setpoint, Kp = 2, Ki = 1, Kd = 0.2 and k = 1, the initial error is 25 °C.

| Quantity | Calculation | Value |
| --- | --- | ---: |
| P | 2 × 25 | 50 |
| I | 0 + 1 × 25 × 0.1 | 2.5 |
| D | 0.2 × (25 − 0) / 0.1 | 50 |
| Heater command | 50 + 2.5 + 50 | 102.5 |
| Next temperature | 25 + (102.5 − 25) × 0.1 | 32.75 °C |

This is a hand calculation from the diagram. The large initial derivative contribution comes from initializing the previous error to zero.

## Suggested follow-up experiment

1. Start each trial at 25 °C with a 150 °C target, Ki = 1, Kd = 0.3 and k = 1.
2. Test Kp = 1, 2 and 4 in separate runs. Stop and restart between trials to reset the shift registers.
3. Add CSV logging for elapsed time, target, temperature and command. Record each trial for the same duration.
4. Compare peak temperature, mean absolute error over the final 10 seconds and time to enter and remain within 147–153 °C. If a trace keeps leaving the band, report that it did not settle during the observation window.

A second experiment could apply a heater limit and compare integral accumulation with and without anti-windup.

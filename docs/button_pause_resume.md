# Pause and resume with the user button

This guide explains how the pause feature works in the firmware.

## What the button does

The blue B1 button is on PC13. The app starts in the `RUNNING` state.

| State before press | What happens | State after press |
| --- | --- | --- |
| `RUNNING` | Stop servo PWM. Stop the LED heartbeat and servo sweep. Print `PAUSED`. | `PAUSED` |
| `PAUSED` | Restart servo PWM. Restart the heartbeat and servo sweep. Print `RESUMED`. | `RUNNING` |

The button is active-low. PC13 reads low while B1 is pressed. The current CubeMX setup already uses a falling-edge interrupt on PC13.

## How one press is detected

The interrupt wakes a button task. The interrupt does not print text or wait.

The task waits 25 ms for button bounce to settle. It accepts the press only if PC13 is still low. It then waits for the button to be released and stable for 25 ms. This prevents one press from changing the state several times.

## How tasks stay in sync

One button task owns the pause state. A mutex is a lock. It lets one task use shared controls at a time. This prevents a pause from racing with a servo update.

When paused, the heartbeat and servo tasks wait for a resume signal. The button task can still use USART2 to print the status message. A second lock keeps UART messages from overlapping.

The button task stops TIM3 Channel 1 when pausing. It starts the same channel when resuming. The servo sweep keeps its last position and continues from there.

## Important servo power note

Stopping PWM on PA6 stops new control pulses. It does **not** turn off the servo's external 5 V supply. The servo may still draw current or hold its position. To cut servo power, the hardware needs a suitable power switch or driver and a connected control signal. This project does not currently have that control configured.


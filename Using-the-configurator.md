## Connect

1. Plug the board in over USB.
2. Open the configurator in Chrome or Edge, and press **Connect**.
3. Pick the board's port in the browser's list.

The header then shows the board, its firmware version and how many
outputs it has. Only one program can use the port at a time: close a
terminal or PlatformIO's monitor first.

## The pages

| Page | What's there |
|---|---|
| **Receiver** | Which receiver, on which port, and the channels live |
| **Outputs** | What drives each output: a receiver channel, a function such as Pitch, or off. The pulses live |
| **Functions** | One page per function, such as Pitch: its channels, its outputs and their travel |
| **Failsafe** | Every output's signal-loss behaviour in one table, with a live test |
| **Sensors** | GPS, Compass, IMU (with an artificial horizon and a Calibrate button) and Barometer |
| **Telemetry** | What the board reports: battery, temperatures, link, and more |
| **Other** | Everything else |

Live values need Helm firmware that can stream them (`cfg stream`).

## Changing settings

- Change a value: the page shows the number of unsaved changes.
- Press **Write to board**. The board checks every value itself; a
  refused one shows why (out of range, port already in use, and so on)
  and stays unchanged.
- Some settings only apply after a restart. The configurator says so and
  offers **Reboot now**; it reconnects by itself afterwards.

Today every write goes straight into the board's flash. That is going to
change to set, then save
([#17](https://github.com/heimdall-suite/heimdall-configurator/issues/17)).

> **Never change settings while the boat is driving.**

**Show hidden settings** shows settings left over from development.
They're hidden because they're not meant to be changed.

## Testing failsafe

On the **Failsafe** page, set each output's behaviour, write, then
switch the transmitter off and watch the outputs. A throttle must go to
its idle value, never "no pulses" (see Helm's
[Setting up a boat](https://github.com/heimdall-suite/heimdall-helm/wiki/Setting-up-a-boat#5-failsafe-what-each-output-does-on-signal-loss)).

## IMU calibration

On the **IMU** page, with the boat **still and level**, press
**Calibrate**. It takes about two seconds, and if the board refuses
(the boat moved, for example) it says why.

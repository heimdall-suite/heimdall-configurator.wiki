| What you see | What to do |
|---|---|
| "This browser can't talk to USB serial devices" | Use Chrome or Edge on a desktop computer. Firefox, Safari and phones don't have Web Serial |
| The board isn't in the port list | Check the cable carries data (some only charge), and try another USB port. Just after flashing, wait until the board has restarted |
| "Couldn't open the port" | Another program has it: close the terminal, PlatformIO's monitor, or another browser tab with the configurator |
| "No reply from the board" | The board runs firmware without the `cfg` interface, or not Helm at all. Flash a current Helm |
| "Protocol version" mismatch | The configurator and the firmware are from different times. Update the one that's older |
| "The board disconnected" | The cable or the board's power. Reconnect |
| A setting is refused | The message says why. The board's own check is the final word: the allowed values are in Helm's [Settings](https://github.com/heimdall-suite/heimdall-helm/wiki/Settings) |
| "The board didn't come back" after a reboot | Unplug it, plug it in again, and press Connect |
| Live values don't move | The firmware may be too old to stream, or the receiver has no signal: check the Receiver page |

Still stuck: [open an issue](https://github.com/heimdall-suite/heimdall-configurator/issues)
with the board, its firmware version (in the header) and what you did.

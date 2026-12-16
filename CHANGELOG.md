# Changelog

## v0.2.0

For ESPHome **2026.12.x**. Use v0.1.1 with ESPHome 2026.11.x.

### Changed

- Rebased on the `usb_audio` component of ESPHome 2026.12.0. It brings in the upstream changes that this component
  would otherwise hide: `usb_host_uac` 1.5.1 with the driver's ring buffer in PSRAM, static microphone buffers, speaker
  availability, and speaker drain and ring count fixes. The gain features are unchanged.

## v0.1.1

### Changed

- Rebased on the `usb_audio` component of ESPHome **2026.11.2**. This brings in the upstream speaker fix
  "Keep the speaker's ring count from wrapping after a volume change"
  ([esphome#23358](https://github.com/esphome/esphome/pull/23358)), which this component would otherwise hide. Only
  the speaker changed upstream; the gain features are unchanged.

## v0.1.0

First release, based on the `usb_audio` component of ESPHome **2026.11.0**.

### Added

- `hardware_gain` option on the `usb_audio` microphone: sets the hardware capture gain (in dB) on the USB device's
  Feature Unit when it connects and before every stream starts. The value is rounded and clamped to what the device
  supports, then read back to confirm.
- `usb_audio` number platform: the capture gain as a Home Assistant entity. It shows the value read back from the
  device, takes its range and step from the device, can be changed while streaming, and can optionally be restored
  after a reboot. Works with the standard `number.set` action.
- Diagnostic logging of the capture path when the device connects: VID/PID, audio formats, UAC version, the terminal
  and Feature Unit chain, and per channel the current, minimum, maximum and resolution of the gain, plus mute state.

### Notes

- Replaces the built-in `usb_audio` component. Without `hardware_gain` or a gain number it behaves exactly like the
  built-in one and sends no extra USB requests.
- UAC 1.0 devices only. Every channel with a volume control gets the same gain.
- Tested with a Lenco LS-50WD V2 USB turntable on an ESP32-S3. Its default +10.5 dB input gain clipped loud
  records; at 0 dB the clipping was gone.

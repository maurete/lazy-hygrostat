# Lazy Hygrostat

A custom humidifier integration for Home Assistant that gradually adjusts target humidity toward the current measured value at a configurable rate.

## Attribution

This integration is based on the [Generic Hygrostat](https://www.home-assistant.io/integrations/generic_hygrostat/) integration in Home Assistant.

## License

This project is licensed under the [Apache License, Version 2.0](LICENSE).

## Features

- All features of the standard Generic Hygrostat integration
- Additional feature: automatic gradual adjustment of target humidity at a configurable rate
- Optional activation threshold: the device only turns on once the humidity crosses it

### Activation threshold

`activation_threshold` (optional, %) gates when the device is allowed to turn on:

- **Dehumidifier mode:** it is a minimum. The device only turns on if the humidity is at or above the threshold.
- **Humidifier mode:** it is a maximum. The device only turns on if the humidity is at or below the threshold.

It only affects turning on, and `toggle_boost` ignores it. Once running, the device turns off following the target humidity and tolerances as usual. This helps when the humidity jumps around, e.g. with air conditioning running, a dehumidifier with a threshold of 75% ignores spikes that stay below that level.

## Installation

TODO

## Configuration

TODO

## Development

This integration extends Home Assistant's Generic Hygrostat with additional automation features while maintaining full compatibility with the original integration's API.

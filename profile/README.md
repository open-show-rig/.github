# open-show-rig

**Show-control components for [ESPHome](https://esphome.io): MIDI, OSC, Art-Net, and friends.**

This is the umbrella project for a family of ESPHome external components that let inexpensive ESP32
hardware take part in live-performance rigs: triggering lights from a MIDI controller, bridging to
OSC and DMX (Art-Net), connecting tablet apps via Bluetooth MIDI, and similar jobs that usually call
for a laptop or a pile of proprietary boxes with limited customization options.

The rest of this page describes the project, lists the component repositories with the actual code,
and holds the shared conventions. Each component lives in its own repository so you can pull in only
what you need.

## Why this exists

Stage rigs, rehearsal rooms, and home studios are full of small protocol-translation jobs: a
footswitch that should change a lighting scene, a MIDI message that should become Art-Net, an iPad
that needs to talk to a keyboard over Bluetooth. ESPHome already gives ESP32 devices a solid
foundation: declarative YAML, OTA updates, a web UI, logging, and a big hardware ecosystem. These
components extend this foundation to show-control protocols. This organization / project provides an
initial home for the external components, at least some of which may eventually become part of the
ESPHome core.

### Design principles

- **Standalone first.** Nothing here requires Home Assistant. If you use Home Assistant, the
  components work with it. At a gig with no network beyond a single switch, they work just as well.
- **Small, composable pieces.** A transport-agnostic MIDI core with separate transports, rather than
  one monolith with every feature compiled in.
- **Real-world tested.** These components were built for working rigs (gigging bands, live
  lighting), not just bench demos.
- **Standard ESPHome idioms.** YAML configuration, existing ESPHome components (`uart`, `tinyusb`,
  BLE, `socket`, `mdns`, and so on) reused wherever possible, and few (ideally no) external dependencies.

## Components

### MIDI

A transport-less MIDI core supporting a separate component per transport, so you include only the
transports you use.

| Repository | Purpose | Status |
|---|---|---|
| [`esphome-midi`](https://github.com/open-show-rig/esphome-midi) | Core MIDI component: message parsing and generation, routing, and a virtual port. The foundation the transports build on. | Beta |
| [`esphome-midi-uart`](https://github.com/open-show-rig/esphome-midi-uart) | Classic serial MIDI (e.g., 5-pin DIN) over UART, input and output. | Beta |
| [`esphome-midi-usb`](https://github.com/open-show-rig/esphome-midi-usb) | USB MIDI device (peripheral) mode via TinyUSB, with up to 16 virtual cables. | Beta |
| [`esphome-midi-ble`](https://github.com/open-show-rig/esphome-midi-ble) | BLE-MIDI server (peripheral) and client (central), including pairing and bonding support for iPads and other hosts. | Beta |
| `esphome-midi-usb-host` | USB MIDI host mode, for interfacing with USB MIDI adapters. | Planned |
| `esphome-midi-rtp` | Apple MIDI / RTP-MIDI over the network. | Planned |
| `esphome-midi-net` | Network MIDI 2.0 over the network (MMA standard). | Planned |

### Other control and lighting protocols

| Repository | Purpose | Status |
|---|---|---|
| `esphome-osc` | Send and receive Open Sound Control messages. | Planned |
| `esphome-artnet` | Art-Net output for DMX lighting, with fades and keep-alive. | Planned |

## Quick start

Components are consumed through ESPHome's `external_components`. For example, to use MIDI over a UART:

```yaml
external_components:
  - source: github://open-show-rig/esphome-midi
    components: [midi]
  - source: github://open-show-rig/esphome-midi-uart
    components: [midi_uart]
```

Each repository's README has the full configuration reference and examples.

## Status and compatibility

This is beta-stage work. Interfaces may change before the first tagged releases, so pin a release
tag or commit in `external_components` once versions exist. Components are developed and tested on
ESP32 with current ESPHome releases; the per-repository READMEs state the exact versions and
frameworks (ESP-IDF or Arduino) each one supports.

## Contributing

Bug reports, hardware test results, and pull requests are welcome in the individual component
repositories. For project-wide questions or ideas, such as a protocol you would like to see covered,
please post in [Discussions](https://github.com/orgs/open-show-rig/discussions).

## Supporting the project

These components are free and open source, and they will stay that way. If they save you time and
you would like to help keep the work going, you can sponsor the project on [GitHub
Sponsors](https://github.com/sponsors/bibach). Bug reports and test results help just as much.

## Acknowledgments

- The [ESPHome](https://esphome.io) project and its contributors.
- The original [UART MIDI input component](https://github.com/muxa/esphome-midi) by
  [muxa](https://github.com/muxa), and the [FortySevenEffects Arduino MIDI
  Library](https://github.com/FortySevenEffects/arduino_midi_library). This work grew from this
  excellent starting point, adding features and incorporating additional transports from the
  library's collection. The components in this collection have been rebuilt from scratch for
  modularity and to minimize dependencies, particularly on the Arduino framework, for broader
  compatibility with modern ESPHome.

*open-show-rig is an independent community project and is not affiliated with or endorsed by ESPHome
or the Open Home Foundation.*

## License

All of the code in the repositories that belong to this project is licensed under the ESPHome
license, which is a combination of the MIT and GPLv3 licenses.  See the LICENSE file in each
repository for details.

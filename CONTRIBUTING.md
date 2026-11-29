# Contributing to open-show-rig

Thanks for your interest! These repositories hold ESPHome external components for show control (MIDI, OSC, Art-Net, and related protocols). Some of this code may eventually move into ESPHome itself, so we follow ESPHome's conventions closely.

By taking part you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to help

- **Test on real hardware.** Reports of "worked / didn't work" with a specific chip, framework, and device are valuable, especially for BLE, USB, and network transports.
- **Report bugs** using the issue form in the relevant repository.
- **Improve docs and examples**, particularly working rig configurations.
- **Fix bugs or add features** via pull request (see below).

For questions and ideas that aren't bugs, please use [Discussions](https://github.com/orgs/open-show-rig/discussions) rather than the issue tracker.

## Before you start

For anything beyond a small fix, please open an issue or discussion first so we can agree on the approach before you invest time. Components are deliberately small and composable (for example, a transport-agnostic core plus separate transport components), and a change may belong in a different repository than you'd expect.

## Development setup

Clone the repository you're working on and point an ESPHome configuration at your local copy:

```yaml
external_components:
  - source:
      type: local
      path: /path/to/esphome-midi-uart/components
```

Each repository's README lists its supported chips, frameworks, and ESPHome versions, along with example configurations to build and test against.

## Code style

We follow the ESPHome developer guide: <https://developers.esphome.io/contributing/code/>. In short:

- **C++:** Google C++ Style Guide with ESPHome's modifications. `lower_snake_case` for functions and variables, `UpperCamelCase` for types, `UPPER_SNAKE_CASE` for constants, trailing underscore on fields, `this->` prefix on members, two-space indent, 120-character lines. Use `const` or enums rather than `#define`.
- **Real-time behavior:** `setup()`, `loop()`, and `update()` must not block (no delays over 10 ms). Avoid heap allocation after `setup()`.
- **Python (config validation):** define configuration keys as `CONF_*` constants, make entities optional, and set `DOMAIN` in each component's `__init__.py` to match its folder name.
- **No Home Assistant dependency.** Components must work fully standalone. Home Assistant integration is fine as an option, never a requirement.
- **Minimal dependencies.** Prefer existing ESPHome components (`uart`, `socket`, `mdns`, BLE, and so on) over external libraries.

Run the repository's lint and format checks before opening a pull request. If a repository doesn't ship its own configuration yet, `clang-format` for C++ and `ruff` for Python are a good baseline.

## Testing

- Build the example and test configurations for each supported chip and framework (ESP-IDF and Arduino where both are supported).
- State in your pull request what you tested on real hardware and what you only compiled.

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Keep changes focused. Separate unrelated fixes into separate pull requests.
3. Update the README and example YAML for any user-visible change.
4. Fill in the pull request template and link the related issue.

Maintainers may ask for changes. Please be patient, as this is a volunteer project.

## Use of AI assistance

Because this code may be proposed upstream, we follow the Open Home Foundation AI policy that applies to ESPHome: <https://contributors.home-assistant.io/start/ai-policy/>. Please read it before submitting AI-assisted contributions, and make sure you understand and can stand behind everything you submit.

## Licensing

Contributions are licensed under the same terms as the repository they're submitted to (see its `LICENSE` file). By opening a pull request, you confirm you have the right to submit the work under those terms.

## Security issues

Please don't report vulnerabilities in public issues. See [SECURITY.md](SECURITY.md).

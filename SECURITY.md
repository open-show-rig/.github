# Security Policy

## Supported versions

These components are in beta. Security fixes are made against the latest tagged release and the `main` branch of each repository. Older releases are not patched.

## Reporting a vulnerability

Please **do not** open a public issue for a security problem.

Report it privately instead:

- **GitHub private vulnerability reporting:** open the affected repository, go to the **Security** tab, and choose **Report a vulnerability**.

Please include the affected component and version, the ESPHome version and framework, steps to reproduce, and the potential impact.

This is a volunteer-run project. We aim to acknowledge reports within about a week and will keep you informed as we investigate. Please allow reasonable time for a fix before disclosing details publicly; we're happy to credit you in the release notes if you'd like.

## Scope

In scope are the code and configuration handling in the repositories of this organization. Examples of issues we care about include memory-safety bugs in protocol parsers, authentication or pairing bypasses (for example BLE bonding), and network-facing handling of untrusted MIDI, OSC, or Art-Net traffic.

Vulnerabilities in ESPHome itself, ESP-IDF, or other upstream projects should be reported to those projects through their own security policies.

Note that several of the protocols supported here (Art-Net, OSC, RTP-MIDI) are unauthenticated by design. Their lack of built-in authentication is a protocol property and not by itself a vulnerability in these components, but suggestions for safer defaults are welcome.

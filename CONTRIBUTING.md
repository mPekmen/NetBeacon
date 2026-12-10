# Contributing to NetBeacon

NetBeacon is currently in the planning stage, not a released network monitoring tool. A software license has not been selected. Please discuss substantial implementation proposals with the maintainer before contributing code.

## Proposing changes

- Read the [roadmap](docs/roadmap.md) and [architecture notes](docs/architecture.md), and check existing [issues](../../issues).
- Describe the user problem, the proposed change, its scope, and concrete acceptance criteria. Distinguish proposed features from implemented ones.
- Keep pull requests focused. For implementation proposals, include a reproducible test plan and document observation limitations and permission requirements.

## Safe development and testing

- Test only on networks and devices you own or are explicitly authorized to use. Prefer synthetic observations and controlled lab networks.
- Avoid intrusive scanning, password attacks, traffic-content collection, and unnecessary probe volume.
- Preserve uncertainty in device discovery: missing responses, randomized identifiers, and isolated clients do not establish a device's identity or offline status.
- Never include real network inventories, credentials, tokens, or private device identifiers in public issues, logs, screenshots, or test fixtures.
- For potential security vulnerabilities, contact the maintainer privately before publishing technical details.

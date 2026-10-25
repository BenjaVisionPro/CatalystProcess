# Catalyst Process

Catalyst Process is for Smalltalk developers who want to model workflows and
build tools for editing them directly. It combines a BPMN object model with
Foundation's Magritte forms and Atelier workspace, plus packages for process
definitions, execution, and Runtime automation. It is a useful starting point
for workflow-driven applications; complete BPMN conformance and production
deployment still need qualification for the behaviour you use.

## Features

- BPMN model objects for processes, tasks, events, gateways, sequence/message
  flows, participants, lanes, and data associations.
- Atelier editing operations for adding, moving, connecting, and organising
  process elements, with assessments before model changes.
- Magritte descriptions and GT views for inspecting and editing process models.
- Design, source, definition, and execution packages with explicit activity
  states and models for messages, signals, timers, loops, and compensation.
- Runtime automation and service integration packages.
- Marketplace, operational release, design licensing, and tenant lifecycle
  models, with separate GT tooling. These are application models rather than
  a claim of an operating public marketplace.

The repository contains both the newer native BPMN editing work and older
design/execution packages. Their presence does not mean every model element
has a fully integrated, deployed execution path.

## Installation

Install Catalyst through [BVC](https://github.com/BenjaVisionPro/bvc#install).
With BVC installed, create and launch a local development project:

```sh
bvc init MyCatalystProject
cd MyCatalystProject
bvc run
```

BVC builds and launches the GT/Pharo DevKit without starting a GemStone deployment.
Your project's BVC configuration selects the components and startup packages.
Package-loading details below describe development inside that environment.

## Package loading

BVC is the environment installation route. Metacello and Rowan describe package
loading within that environment; their package coverage differs. The
`BaselineOfCatalystProcess` baseline includes an `atelier` group for editing
and GT examples, and depends on Catalyst Foundation and Runtime.

## Architecture and development

The repository includes dated architecture and execution handovers:

- [Process architecture, 20 September 2026](process/Catalyst-Process-Architecture-2026-09-20.docx)
- [Execution sprint handover, 21 September 2026](process/Catalyst-Process-Execution-Sprint-Handover-2026-09-21-current.docx)

These are design/development records, not a current production certification.
The `BVC-BPM-Examples`, `BVC-BPM-GT-Examples`, and `BVC-BPM-Tests` packages
provide entry points for checking the areas your application depends on.

## License

This repository is licensed under the [Catalyst Developer License](LICENSE).

Each developer using Catalyst for development needs an active
BenjaVision-Catalyst subscription: **$5 per month, billed annually at $60 per
developer**, including access to the BenjaVision-Catalyst repository. New products,
updates, bug fixes, and recompilation require active developer subscriptions.
Automated build machines do not need separate subscriptions.

Products lawfully built during active subscriptions may continue to be used,
hosted, sold, and distributed indefinitely without runtime royalties. Customers
and operators do not need subscriptions solely to use or distribute those builds.
Commercial and proprietary products are permitted; this license does not require
you to publish your own source code.

Existing license grants and separately licensed third-party material remain
unaffected. See [LICENSE](LICENSE) for the complete terms.

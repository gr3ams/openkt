<h1 align="center">OpenKT</h1>
<p align="center"><strong>Exploring the hardware and firmware of Kunteng motor controllers.</strong></p>

<p align="center">
  <img alt="Research" src="https://img.shields.io/badge/status-research-ffd697?style=flat-square&amp;labelColor=1a2024">
  <img alt="Kunteng KT" src="https://img.shields.io/badge/controller-Kunteng%20KT-bddffa?style=flat-square&amp;labelColor=1a2024">
</p>

<p align="center">
  <a href="README.ru.md">По-русски</a> ·
  <a href="https://github.com/gr3ams/openkt-display">OpenKT Display ↗</a>
</p>

The first controller on the bench is a **KT48ZWSRKT-SJT02L** from a snow drift trike. The question behind OpenKT is whether we can document this hardware well enough to build and verify an independent firmware implementation.

> [!NOTE]
> **Research stage.** There is no firmware release or verified board support yet. The ESP32 dashboard, UART decoder and capture tools live in [OpenKT Display](https://github.com/gr3ams/openkt-display).

## Two projects, two boards

| Project | Runs on | Scope |
| --- | --- | --- |
| **OpenKT** | KT motor controller, planned | Hardware identification, stock behaviour and firmware feasibility |
| [**OpenKT Display**](https://github.com/gr3ams/openkt-display) | ESP32-WROOM-32 | Mobile dashboard, simulated telemetry and receive-only UART capture |

## First research questions

- [ ] Which PCB revision and microcontroller are inside the reference unit?
- [ ] What does the stock controller transmit at startup, with and without a display?
- [ ] Which LCD3 settings match the observed behaviour on this revision?
- [ ] What happens when display communication stops or resumes?
- [ ] What evidence would establish that a firmware experiment is reversible?

## Contributing observations

A useful report identifies the controller label, board revision if known, display model and the conditions under which the observation was made. Include a short, anonymised trace if available. Mark interpretations separately from measurements so other contributors can test them.

For dashboard bugs and ESP32 feature requests, use [OpenKT Display issues](https://github.com/gr3ams/openkt-display/issues).

---

OpenKT is an independent project. It has no affiliation with Kunteng.

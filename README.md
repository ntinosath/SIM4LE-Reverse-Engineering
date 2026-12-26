# Siemens SIM4LE · ECU Tuning & Reverse Engineering

**An independent calibration reference for Mercedes-Benz M111 Kompressor engines running Siemens SIM4LE.**

When I started looking into the SIM4LE on the M111 Kompressor, I found very little public information about the maps or how the ECU uses them. I checked the map definitions from ECM Titanium and the ones I’d found online against the SIM4LE firmware. Both sets had errors.

I’m sharing my WinOLS map pack and research notes here so other M111 owners can build on what I’ve found.

I used the calibration layout of the closely related SIM4LKE as a guide to locate some maps in the SIM4LE firmware. I checked my findings against the C166 instruction set manual, standard OBD-II PIDs and published DTC lists. The [catalog](docs/catalog.md) shows which maps I’ve traced through the SIM4LE code and where I’m still relying on a SIM4LKE definition.

I’ve tested most of the core fueling, ignition, boost and limiter maps in the `.kp` file. They worked as expected unless otherwise noted.

A map editor alone is not enough to tune this ECU properly. You will also need Mercedes-Benz diagnostic software: STAR Diagnosis (DAS) at a minimum for live data, adaptation resets and fault memory, and ideally Vediamo for direct access to ECU measured values during calibration. Without them you are tuning blind.

> [!IMPORTANT]
> **A note to professional tuners and "wannabe" tuners**
>
> I know this project will inevitably find its way into the hands of professional tuners. I hope you won't charge your customers unreasonable prices for information you found **FREELY** available on the internet.
>
> I'm also fully aware that some "wannabe" tuners will stumble across this project, download the map pack and suddenly start selling tunes for this platform, claiming to be specialists overnight.
>
> **To those people, please be careful...**
>
> Unfortunately, that's a risk **I'm willing to take** in order to share this knowledge with the M111 community.
>
> **Knowledge should be shared.**

The research focuses on the following ECU and software version.

| Parameter          | Identification                |
| ------------------ | ----------------------------- |
| Manufacturer       | Siemens                       |
| ECU                | SIM4LE                        |
| Hardware reference | 5WK90420                      |
| Software reference | M100062010051                 |
| Engine family      | Mercedes-Benz M111 Kompressor |
| Flash size         | 512 KiB                       |

[Map catalog](docs/catalog.md) · [Axis values](docs/axes.md) · [WinOLS map pack](data/SIM4LE-5WK90420-M100062010051.kp)

## Tuning reference

| System                                                                 | Coverage                                                                                                                 |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| [Air metering and cylinder filling](docs/air.md)                       | MAF scaling, flow correction, pressure-based filling and intake cam switching                                            |
| [Torque model](docs/torque-model.md)                                   | F292 and F3B2, driver and transmission requests, torque monitoring, E2FC charge targets and the E0C4 open-loop threshold |
| [Boost monitoring](docs/boost-monitoring.md)                           | Overboost and underboost calculations, diagnostic conditions and bypass fallback                                         |
| [Fuel delivery](docs/fuel.md)                                          | Injector constant, dead time, pressure compensation, minimum pulse, full-load enrichment and starting                    |
| [Lambda and adaptation](docs/feedback.md)                              | Tip-in and tip-out, closed-loop response, long-term fuel trim regions and blending                                       |
| [Ignition and shifting](docs/shift.md)                                 | Base and reference timing, minimum spark, BB35 torque reduction and automatic transmission intervention                  |
| [Speed limits and fuel cut](docs/limits.md)                            | Progressive intervention, overrun and per-cylinder injection masks                                                       |
| [Exhaust and catalyst temperature](docs/catalyst-temperature-model.md) | EC0C and EC8C, closed-loop correction, thermal response and diagnostic use                                               |
| [Catalyst and oxygen sensor diagnostics](docs/diagnostics.md)          | Monitor windows, deviation references, signal processing and evaluation criteria                                         |

## Working with the calibration

Start with the [image layout and conversion guide](docs/method.md). Identify the software build and active calibration block before transferring any map definition. The catalog uses decoded file offsets for the first block and records which of the five copies share identical data. Axis addresses point to the first breakpoint.

For a practical example, follow the [torque and airflow overview](docs/torque.md) from the torque request to the bypass actuator. The [detailed calculation](docs/torque-model.md) shows how a request at 4,000 rpm becomes a cylinder charge in mg/stk, a flow in kg/h and a pressure estimate. The [boost monitor](docs/boost-monitoring.md) then explains how a diagnostic can change the actuator command.

## Map pack

The [WinOLS map pack](data/SIM4LE-5WK90420-M100062010051.kp) contains the map definitions from the catalog in a form that WinOLS can import directly. It holds positions, dimensions, storage formats, axes and names only. It contains no firmware data. It is specific to software reference M100062010051; check the fingerprints in the [reproduction guide](docs/method.md) before applying it to another image. I named the maps and folders in English based on my interpretation of their functions.

## Scope and contributions

In the catalog, **T** (traced) entries have a documented calculation path in SIM4LE code and **C** (candidate) entries have a known code reference with a provisional interpretation. **KP** entries carry the SIM4LKE definition at an address confirmed in the SIM4LE image, and **Open** entries have no settled interpretation. Some engineering units remain estimates. Firmware analysis alone cannot establish the active calibration, measured torque or safe operating limits of a modified engine.

Contributions are welcome. Include the build, offset, axes, conversion and a reproducible code reference or anonymized measurement. See [validation and open research](docs/validation.md) for the evidence needed to refine a definition.

This repository contains documentation and calibration metadata. Firmware, flash files, manufacturer documents and personal logs are excluded and will not be accepted. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## Disclaimer

**No affiliation.** This is an independent community project. It is not affiliated with, endorsed by or supported by Siemens AG, Continental AG, Mercedes-Benz Group AG or any of their subsidiaries. Product names, ECU designations and part numbers are used solely to identify the hardware and software this documentation describes. All trademarks remain the property of their respective owners.

**Research and off-highway use only.** The material is published for education, research, interoperability and diagnostic purposes. Modifying the calibration of a vehicle may void its type approval, breach emissions regulations and invalidate insurance or roadworthiness certification in your jurisdiction. Compliance with all applicable laws is solely the responsibility of the person making the modification. This project does not describe, and will not accept contributions that describe, how to disable or defeat emissions-related monitors or diagnostics.

**No warranty.** Addresses, scalings, units and interpretations are the result of static analysis and are provided as is. Many are estimates and some may be wrong. Incorrect calibration can destroy an engine. Nothing here is a recommendation for any specific value. The authors accept no liability for any damage, loss or legal consequence arising from the use of this material.

**No proprietary material.** The repository does not contain, and does not distribute, ECU firmware, flash images, DAMOS/A2L files, service manuals or any other manufacturer documentation.

**Notices.** If you believe content in this repository infringes your rights, open an issue describing the content and the basis of the claim, and it will be reviewed promptly. See [NOTICE](NOTICE).

## License

Everything in this repository (`docs/`, `data/`, `README.md`) is licensed under [CC BY-NC-SA 4.0](LICENSE-DOCS). You may copy, mirror, translate and build on it freely, with attribution, as long as it stays free and under the same license. **Selling it, putting it behind a paywall, or bundling it with paid products or services is not permitted.**

# MANTIS

[![MANTIS](assets/mantis.svg)](https://github.com/netgroup/mantis-framework)
[![License: MIT](https://img.shields.io/badge/license-MIT-2ea44f)](LICENSE)
[![Malware captures: 2,875](https://img.shields.io/badge/malware_captures-2%2C875-d73a49)](#datasets)
[![Target: Windows malware](https://img.shields.io/badge/target-Windows_malware-0078d4)](#tools)
[![Paper: link coming soon](https://img.shields.io/badge/paper-link_coming_soon-8250df)](#paper-and-citation)

MANTIS (MAlware Network Traces Identification System) is a set of tools for generating network traffic datasets from malware samples, reliably and automatically.

> [!TIP]
> **Want to use the datasets?** Use the [MANTIS Mixer](https://github.com/netgroup/mantis-mixer) to generate the labeled traces you want.

MANTIS runs Windows malware in controlled virtual machines and identifies which packets the malware sent, even when it injects code into legitimate processes. It separates them from everything else the machine sends.

[Tools](#tools) · [Datasets](#datasets) · [Create a new dataset](#create-a-new-dataset) · [Paper and citation](#paper-and-citation)

## Tools

MANTIS has three components: the **Tracer** identifies the malware's traffic, the **Scaler** repeats the analysis on many samples, and the **Mixer** combines the traces you choose into one labeled trace.

### Tracer: attribute the traffic

![Good and malicious processes share one network port. MANTIS separates the packets sent by the malware.](assets/tracer.svg)

An infected machine also sends traffic from Windows and from legitimate applications, so not all of it belongs to the malware. Looking only at the malware process misses traffic, because malware can inject code into other processes.

The [Tracer](https://github.com/netgroup/mantis-tracer) is a Windows kernel driver that follows a malware execution across processes and threads, including child processes and injected code. It logs the network sockets they open and close. MANTIS uses these logs to find the malware's packets in the full capture.

### Scaler: analyze a whole collection

[![A malware collection is distributed to many virtual machines, which produce one traffic trace per sample.](assets/scaler.svg)](https://github.com/netgroup/mantis-scaler)

The [Scaler](https://github.com/netgroup/mantis-scaler) distributes a malware collection across a pool of Windows virtual machines. It captures their traffic, combines it with the Tracer logs, and saves one trace per sample.

### Mixer: compose your own trace

[![Three traces are chosen from a list and mixed into one labeled trace.](assets/mixer.svg)](https://github.com/netgroup/mantis-mixer)

The [Mixer](https://github.com/netgroup/mantis-mixer) lets you choose malware and background traces and mix them. It produces one PCAP file and a CSV file with a label for each packet.

## Datasets

Use the [MANTIS Mixer](https://github.com/netgroup/mantis-mixer) to create a labeled trace from one or more datasets. Its repository explains how to install and use it.

These datasets are available:

| Dataset | Source | Captures | Packets |
| --- | --- | ---: | ---: |
| [**MANTIS-001**](https://github.com/netgroup/bazaar-2025-08-trace) | Malware from the Bazaar collection, August 2025 | 2,652 | 1,943,316 |
| [**MANTIS-002**](https://github.com/netgroup/virussign-traces) | Malware from the VirusSign collection, June 2024 | 223 | 232,572 |
| [**Background**](https://github.com/netgroup/background-trace) | Outlook, Skype, Teams, and web browsing on Windows 11 | 6 | 205,748 |

The malware datasets contain packet captures, not malware executables. Each repository includes a YAML file that describes every capture.

A malware label tells you which malware execution generated a packet, not whether the packet is harmful. For example, malware may contact a legitimate website to check its connection.

## Create a new dataset

To collect traffic from your own malware samples, install the [Tracer](https://github.com/netgroup/mantis-tracer) in a Windows virtual machine, then set up the [Scaler](https://github.com/netgroup/mantis-scaler). To download all the tools together:

```bash
git clone --recurse-submodules https://github.com/netgroup/mantis-framework.git
```

**Have you created a new dataset with MANTIS?** Tell us in the [mantis-research group](https://groups.google.com/g/mantis-research) or write to [mantis-research@googlegroups.com](mailto:mantis-research@googlegroups.com).

## Paper and citation

MANTIS is described in the manuscript *Accurate Attribution of Malware Network Traffic for Evolving Security Datasets*. The link will be added here when a public version is available.

```bibtex
@misc{mantis,
  title  = {Accurate Attribution of Malware Network Traffic for Evolving Security Datasets},
  author = {Bracciale, Lorenzo and Sidoretti, Giulio and Calavaro, Marco and Di Gaetano, Eugenio and Mayer, Andrea and Salsano, Stefano and Bianchi, Giuseppe and Loreti, Pierpaolo},
  year   = {2026},
  note   = {Manuscript}
}
```

## Contributors

MANTIS is developed at the CNIT NAM Lab and the University of Rome Tor Vergata.

- Lorenzo Bracciale ([@lorenzobracciale](https://github.com/lorenzobracciale))
- Giulio Sidoretti ([@giulio-sido](https://github.com/giulio-sido))
- Marco Calavaro ([@IlConteCvma](https://github.com/IlConteCvma))
- Eugenio Di Gaetano ([@EugenioDiGaetano](https://github.com/EugenioDiGaetano))
- Andrea Mayer ([@skorpion17](https://github.com/skorpion17))
- Stefano Salsano ([@StefanoSalsano](https://github.com/StefanoSalsano))
- Giuseppe Bianchi
- Pierpaolo Loreti ([@pierpaolo-loreti](https://github.com/pierpaolo-loreti))

Thanks also to [@d3af90d](https://github.com/d3af90d) and [@Hastatus12](https://github.com/Hastatus12) for their code contributions.

## License

The MANTIS tools are released under the [MIT License](LICENSE).

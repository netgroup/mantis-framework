# MANTIS Framework

MANTIS is a framework for accurate attribution, collection, and composition of malware network traffic datasets. It supports reproducible research on network security systems, including traffic analysis, intrusion detection, malware communication analysis, and dataset-driven evaluation.

The framework provides a toolchain for turning controlled malware executions into labeled network traces and reusable benchmark datasets.

## Repository Structure

This repository is the entry point for the MANTIS toolchain.

- `tracer/`: Windows kernel-level tracer for attributing network activity to malware-related processes and threads.
- `scaler/`: orchestration layer for large-scale malware execution and trace collection across controlled Windows virtual machines.
- `mixer/`: trace composition tool for building labeled datasets by combining malware traces with benign background traffic (to be added as a submodule).
- `datasets/`: metadata, descriptors, checksums, and download instructions for released MANTIS datasets.
- `experiments/`: experimental artifacts used to evaluate MANTIS.
- `docs/`: documentation for installing, configuring, and using the framework.

Tool components are maintained as independent repositories and included here as Git submodules.

## Datasets

Large packet captures are not stored directly in Git. Dataset folders contain descriptors, metadata, checksums, and download instructions pointing to archival releases.

Released datasets:

- `MANTIS-001`: malware traffic traces generated from the Bazar 2025-08 collection.
- `MANTIS-002`: malware traffic traces generated from the VirusSign 2024-06-09 collection.
- `background`: benign background traffic traces used for dataset composition and evaluation.

## Getting Started

Clone the repository with submodules:

```bash
git clone --recursive https://github.com/netgroup/mantis-framework.git
```

If the repository was cloned without submodules:

```bash
git submodule update --init --recursive
```

## Citation

If you use MANTIS, its tools, or its datasets in academic work, please cite the associated paper.

```bibtex
@article{mantis,
  title   = {Accurate Attribution of Malware Network Traffic for Evolving Security Datasets},
  author  = {...},
  journal = {IEEE Transactions on Network and Service Management},
  year    = {2026}
}
```

## License

License information for each component is provided in the corresponding submodule. Dataset usage terms are provided in each dataset folder.

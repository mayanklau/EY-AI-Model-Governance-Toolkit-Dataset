# EY AI Model Governance Toolkit Dataset

This repository hosts the deep-signal fingerprint archive used by the EY AI Model Provenance Kit.

## Release Asset

The dataset archive is distributed as a GitHub release asset:

- `deep-signals.zip`
- SHA-256: `b94040b668bea03e44b95a69c8554046d68fe0325b54ce64141bbf40765e48e9`
- Size: approximately 908 MB

Direct download URL:

```text
https://github.com/mayanklau/EY-AI-Model-Governance-Toolkit-Dataset/releases/download/deep-signals-v1/deep-signals.zip
```

## Usage

Configure the provenance kit to use this archive:

```bash
export PROVENANCEKIT_HF_DEEP_SIGNALS_URL=https://github.com/mayanklau/EY-AI-Model-Governance-Toolkit-Dataset/releases/download/deep-signals-v1/deep-signals.zip
provenancekit download-deepsignals-fingerprint
```

## Attribution

This dataset archive mirrors deep-signal weight fingerprints originally distributed for Model Provenance Kit under the Creative Commons Attribution 4.0 license.

Original dataset:

```text
https://huggingface.co/datasets/cisco-ai/model-provenance-kit
```

License:

```text
CC-BY-4.0
```

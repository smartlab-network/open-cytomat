# Architecture — `open-cytomat`

> Scaffolded from the repository name and the observed layout; **verify and correct this file**.

## Role in the network

| Item | Value |
| --- | --- |
| Inferred role | layer 1 — Python driver |
| Basis | serial/API wrapper for one instrument |
| Detected manifests | pyproject.toml |
| Top-level directories | src, tests, docs |

The network standard is three layers per device:

1. **Layer 1 — Python driver**: transport, framing, error mapping. Imports no `sila2`, no GUI toolkit.
2. **Layer 2 — SiLA 2 connector**: a committed FeatureDefinition (`*.sila.xml`) plus an adapter over layer 1.
3. **Layer 3 — GUI**: a SiLA 2 *client*; never opens a serial port.

Because the GUI and the lab execution system (pythonLab -> laborchestrator -> pythonlabscheduler) issue the same
RPCs, an experiment assembled interactively can be replayed 1:1 by the LES.

## TODO

- Which layer does this repository implement, and which layers does it consume?
- Where do the layer boundaries sit in the code (module or package)?
- What is the public API surface that other repositories rely on?

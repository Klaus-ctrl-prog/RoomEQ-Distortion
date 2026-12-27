# REW distortion analyzer

### [Get the source code](https://github.com/Klaus-ctrl-prog/rew-distortion-analyzer/archive/refs/heads/main.zip) · Python 3.12 or later

In the extracted project folder, use a virtual environment and run `python -m pip install .`. No packaged app is available.

[Deutsch](README.md) · [Manual and test history](HANDBUCH.md) · [Specification](docs/SPECIFICATION.md)

The distortion analyzer compares sweeps and shows total harmonic distortion (THD), harmonics H2 to H9 and noise across frequency. Use it to check a measurement chain.

Independent project with no affiliation to Room EQ Wizard (REW).

## Limits

Use sine sweeps with distortion versus frequency. Access to the local REW API is read-only. An unusual value alone cannot identify a loudspeaker fault.

## Start in three steps

1. Extract the source and open a terminal next to `pyproject.toml`. Use Python 3.12 or later in a virtual environment.
2. Install the local package with `python -m pip install .`
3. Run `python -m rew_distortion.compare --help` for help. This does not start a measurement. See the [manual](HANDBUCH.md) for data requirements and options.

## Test status

The comparison help opened offline. Tests cover reading and interpreting REW values. Validation with a real near and far measurement pair is pending.

## Workflow

![Select sweeps – Local measurement folders. Compare distortion – THD, H2 to H9 and noise. Read findings – Markdown and JSON](docs/start-en.svg)

[Report a problem](https://github.com/Klaus-ctrl-prog/rew-distortion-analyzer/issues) · [Report a security issue privately](SECURITY.md)

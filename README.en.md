# RoomEQ-Distortion

### [Get the source code](https://github.com/Klaus-ctrl-prog/RoomEQ-Distortion/archive/refs/heads/main.zip) · Python 3.12 or later

**Optional distortion check · formerly rew-distortion-analyzer**

In the extracted project folder, use a virtual environment and run `python -m pip install .`. No packaged app is available.

[Deutsch](README.md) · [Manual and test history](HANDBUCH.md) · [Specification](docs/SPECIFICATION.md) · [Changes](CHANGELOG.md)

The distortion analyzer compares sweeps and shows total harmonic distortion (THD), harmonics H2 to H9 and noise across frequency. Use it to check a measurement chain.

Independent project with no affiliation to Room EQ Wizard (REW).

## Moving to RoomEQ-Distortion

Keep your measurement folders, reports and commands. The package is still `rew-distortion` and the Python module is `rew_distortion`. Choose a fresh output folder for each run to preserve earlier reports.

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

[Report a problem](https://github.com/Klaus-ctrl-prog/RoomEQ-Distortion/issues) · [Report a security issue privately](SECURITY.md)

# DeepSpeech — Modern Python Wheels

[![Release](https://img.shields.io/github/v/release/Soebb/deepspeech?label=release)](https://github.com/Soebb/deepspeech/releases/tag/v0.9.3)
[![Platforms](https://img.shields.io/badge/platforms-Linux%20%7C%20Windows-informational)](#supported-platforms)
[![Python](https://img.shields.io/badge/python-3.10--3.15-blue)](#supported-python-versions)

This repository is a community-maintained fork of [Mozilla DeepSpeech](https://github.com/mozilla/DeepSpeech), focused on making the original **DeepSpeech 0.9.3 Python package** installable on modern CPython versions.

The original DeepSpeech 0.9.3 release predates Python 3.10. This project provides rebuilt, platform-specific Python wheels for **CPython 3.10 through 3.15** on **Linux x86_64** and **Windows x86_64**.

> These are compatibility rebuilds of DeepSpeech 0.9.3, not a new speech-recognition engine or an official Mozilla release. The acoustic model and scorer are separate downloads.

## Features

- Rebuilt DeepSpeech 0.9.3 Python bindings for modern CPython.
- 12 prebuilt wheels: six Python versions on each of two platforms.
- Standard wheel filenames, compatible with normal `pip` installation.
- Build and installation/import smoke tests run through GitHub Actions.
- Release assets are hosted in GitHub Releases (not temporary Actions artifacts).

## Supported platforms

| Operating system | Architecture | Python versions |
|---|---|---|
| Linux | x86_64 | CPython 3.10, 3.11, 3.12, 3.13, 3.14, 3.15 |
| Windows | x86_64 | CPython 3.10, 3.11, 3.12, 3.13, 3.14, 3.15 |

**Not currently provided:** macOS, ARM/aarch64, 32-bit systems, PyPy, or other Python implementations. The Linux wheels are built for the x86_64 Linux environment used by this project; they are not tagged as manylinux wheels, so compatibility with older or substantially different Linux distributions is not guaranteed.

## Download the wheels

All 12 wheels are available from the **[DeepSpeech v0.9.3 GitHub Release](https://github.com/Soebb/deepspeech/releases/tag/v0.9.3)**.

Choose the file matching both your Python version and operating system:

| Python | Linux x86_64 | Windows x86_64 |
|---|---|---|
| 3.10 | [deepspeech-0.9.3-cp310-cp310-linux_x86_64.whl](https://github.com/Soebb/deepspeech/releases/download/v0.9.3/deepspeech-0.9.3-cp310-cp310-linux_x86_64.whl) | [deepspeech-0.9.3-cp310-cp310-win_amd64.whl](https://github.com/Soebb/deepspeech/releases/download/v0.9.3/deepspeech-0.9.3-cp310-cp310-win_amd64.whl) |
| 3.11 | [deepspeech-0.9.3-cp311-cp311-linux_x86_64.whl](https://github.com/Soebb/deepspeech/releases/download/v0.9.3/deepspeech-0.9.3-cp311-cp311-linux_x86_64.whl) | [deepspeech-0.9.3-cp311-cp311-win_amd64.whl](https://github.com/Soebb/deepspeech/releases/download/v0.9.3/deepspeech-0.9.3-cp311-cp311-win_amd64.whl) |
| 3.12 | [deepspeech-0.9.3-cp312-cp312-linux_x86_64.whl](https://github.com/Soebb/deepspeech/releases/download/v0.9.3/deepspeech-0.9.3-cp312-cp312-linux_x86_64.whl) | [deepspeech-0.9.3-cp312-cp312-win_amd64.whl](https://github.com/Soebb/deepspeech/releases/download/v0.9.3/deepspeech-0.9.3-cp312-cp312-win_amd64.whl) |
| 3.13 | [deepspeech-0.9.3-cp313-cp313-linux_x86_64.whl](https://github.com/Soebb/deepspeech/releases/download/v0.9.3/deepspeech-0.9.3-cp313-cp313-linux_x86_64.whl) | [deepspeech-0.9.3-cp313-cp313-win_amd64.whl](https://github.com/Soebb/deepspeech/releases/download/v0.9.3/deepspeech-0.9.3-cp313-cp313-win_amd64.whl) |
| 3.14 | [deepspeech-0.9.3-cp314-cp314-linux_x86_64.whl](https://github.com/Soebb/deepspeech/releases/download/v0.9.3/deepspeech-0.9.3-cp314-cp314-linux_x86_64.whl) | [deepspeech-0.9.3-cp314-cp314-win_amd64.whl](https://github.com/Soebb/deepspeech/releases/download/v0.9.3/deepspeech-0.9.3-cp314-cp314-win_amd64.whl) |
| 3.15 | [deepspeech-0.9.3-cp315-cp315-linux_x86_64.whl](https://github.com/Soebb/deepspeech/releases/download/v0.9.3/deepspeech-0.9.3-cp315-cp315-linux_x86_64.whl) | [deepspeech-0.9.3-cp315-cp315-win_amd64.whl](https://github.com/Soebb/deepspeech/releases/download/v0.9.3/deepspeech-0.9.3-cp315-cp315-win_amd64.whl) |

The `cp310`, `cp311`, etc. parts identify the CPython version. For example, a CPython 3.12 user on 64-bit Windows should download the `cp312-cp312-win_amd64.whl` file.

## Installation

It is recommended to use a virtual environment.

### 1. Create a virtual environment

**Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

**Windows (PowerShell):**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

Replace `3.12` with the Python version you intend to use.

### 2. Download and install the matching wheel

Download the correct `.whl` file from the [release assets](https://github.com/Soebb/deepspeech/releases/tag/v0.9.3), then install it:

```bash
python -m pip install ./deepspeech-0.9.3-cp312-cp312-linux_x86_64.whl
```

On Windows, use the matching `win_amd64.whl` filename:

```powershell
python -m pip install .\deepspeech-0.9.3-cp312-cp312-win_amd64.whl
```

The filenames above are examples for Python 3.12. Use the wheel matching your actual Python version and platform. `pip` will reject a wheel whose tags do not match the active interpreter.

### 3. Verify the installation

```bash
python -c "import deepspeech; print('DeepSpeech import successful')"
```

You can also check the installed package:

```bash
python -m pip show deepspeech
```

## Quick usage

DeepSpeech requires an acoustic model file (`.pbmm`) and, optionally, a scorer (`.scorer`). These are **not included in the Python wheel**.

Download the original English model and scorer from Mozilla's v0.9.3 release:

- [deepspeech-0.9.3-models.pbmm](https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/deepspeech-0.9.3-models.pbmm)
- [deepspeech-0.9.3-models.scorer](https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/deepspeech-0.9.3-models.scorer)

Then transcribe a WAV file:

```bash
deepspeech \
  --model deepspeech-0.9.3-models.pbmm \
  --scorer deepspeech-0.9.3-models.scorer \
  --audio input.wav
```

The command-line interface and Python API follow the original DeepSpeech 0.9.3 usage. See the [Mozilla DeepSpeech 0.9.3 documentation](https://deepspeech.readthedocs.io/en/r0.9/) for additional options and API examples.

## An easier way to try DeepSpeech: pydeepspeech

If you want to test or use DeepSpeech without manually selecting a wheel, downloading model files, or setting up the transcription pipeline yourself, take a look at:

**[Soebb/pydeepspeech](https://github.com/Soebb/pydeepspeech)**

`pydeepspeech` is a simple speech-to-text tool for WAV recordings. It uses DeepSpeech 0.9.3 together with WebRTC VAD to split long audio into speech segments before transcription.

It supports the same platforms and Python versions listed above. Its installer automatically selects the matching DeepSpeech wheel for your Python version and operating system, and it can download the default English model and scorer on first use.

Install it directly from GitHub:

```bash
python -m pip install --upgrade pip
python -m pip install "git+https://github.com/Soebb/pydeepspeech.git"
```

Transcribe a WAV file:

```bash
pydeepspeech --wav_file input.wav --aggressive 1 --out_file transcript.txt
```

For custom models, the Python API, audio requirements, and more options, see the **[pydeepspeech README](https://github.com/Soebb/pydeepspeech#readme)**.

## Build information

The wheels are built from the DeepSpeech 0.9.3 codebase with the native library and Python bindings compiled for each target environment. The build workflow uses GitHub Actions and validates each wheel by installing it and running an import smoke test.

- [Build workflow](https://github.com/Soebb/deepspeech/actions/workflows/modern-python-wheels.yml)
- [Workflow runs](https://github.com/Soebb/deepspeech/actions)
- [Published wheels](https://github.com/Soebb/deepspeech/releases/tag/v0.9.3)

## Upstream project and documentation

This repository is based on [Mozilla DeepSpeech](https://github.com/mozilla/DeepSpeech). For the original project documentation, architecture, model details, and usage guidance, see:

- [Mozilla DeepSpeech repository](https://github.com/mozilla/DeepSpeech)
- [DeepSpeech 0.9.3 documentation](https://deepspeech.readthedocs.io/en/r0.9/)
- [Original v0.9.3 release](https://github.com/mozilla/DeepSpeech/releases/tag/v0.9.3)

## License

DeepSpeech is distributed under the **Mozilla Public License 2.0 (MPL-2.0)**. See the [LICENSE](LICENSE) file for the applicable terms.

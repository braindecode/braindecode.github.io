Braindecode package version: 2.2.0dev0

Documentation scope: https://braindecode.org/dev/

Source commit: [b5f96cd3bbbaa8a23a318c1cb47c74286a32fce5](https://github.com/braindecode/braindecode/tree/b5f96cd3bbbaa8a23a318c1cb47c74286a32fce5)

Canonical HTML: [Installation from PyPI](https://braindecode.org/dev/install/install_pip.html)

---

<a id="install-pip"></a>

<a id="installing-from-pypi"></a>

# Installing from PyPI

Braindecode can be installed via pip from [PyPI](https://pypi.org/project/braindecode).

#### NOTE
We recommend the most updated version of pip to install from PyPI.

For GPU support, follow the [PyTorch installation guide](https://pytorch.org/get-started/locally/) before installing Braindecode. Install a
compatible GPU driver and choose CUDA for NVIDIA GPUs or ROCm for supported AMD GPUs. On
Apple Silicon, the macOS build of PyTorch includes MPS.

Then install Braindecode with pip.

```console
pip install braindecode
```

Braindecode can also be installed along [MOABB](https://moabb.neurotechx.com) to download open datasets:

```bash
pip install "braindecode[moabb]"
```

Braindecode can also be installed with all optional dependencies for testing and
documentation building:

```bash
pip install "braindecode[all]"
```

<a id="choosing-a-device"></a>

## Choosing a device

Choose a PyTorch device from the table below. Move the model and its inputs to that
device with `model.to(device)` and `x = x.to(device)`. Support for individual
operations varies by backend.

| Hardware                | Device   | Availability check                  |
|-------------------------|----------|-------------------------------------|
| CPU                     | `"cpu"`  | Always available                    |
| Apple Silicon GPU (MPS) | `"mps"`  | `torch.backends.mps.is_available()` |
| NVIDIA GPU (CUDA)       | `"cuda"` | `torch.cuda.is_available()`         |
| AMD GPU (ROCm)          | `"cuda"` | `torch.cuda.is_available()`         |

See the [Frequently Asked Questions (FAQ)](../help.html) section if you have a problem.

<!-- This (-*- rst -*-) format file contains commonly used link targets
and name substitutions.  It may be included in many files,
therefore it should only contain link targets and name
substitutions.  Try grepping for "^\.\. _" to find plausible
candidates for this list. -->
<!-- NOTE: reST targets are
__not_case_sensitive__, so only one target definition is needed for
nipy, NIPY, Nipy, etc... -->
<!-- braindecode -->
<!-- mne -->
<!-- moabb -->
<!-- main dependencies -->
<!-- git stuff -->
<!-- other stuff -->
<!-- spd_learn -->
<!-- vim: ft=rst -->

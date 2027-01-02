# Open-Source PyMOL

Open-Source PyMOL displays molecular structures interactively and renders images from scripts.

Open-Source PyMOL is developed by the [Open-Source PyMOL project](https://pymol.org/#opensource). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `pymol` · `3.1.0-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/pymol/3.1.0-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/pymol) and [GHCR](https://github.com/taffish/pymol/pkgs/container/pymol).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Graphical Interface](#graphical-interface) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**Open-source PyMOL 3.1.0** defaults to `pymol -c` for scripts without a display. Choose `pymol-gui` after the launcher for the interactive desktop in a browser. The desktop needs a reachable port. The image also provides `python` and `python3` for the PyMOL API and `ffmpeg` for movie export.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install pymol 3.1.0-r1
```

## Quick Start

Use Docker on a trusted host with port `5801` free. No structure file is required to launch. The default session has no VNC password, so keep it on loopback.

```sh
(
  export TAFFISH_CONTAINER_BACKEND=docker
  export TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:5801:5801"
  taf-pymol-v3.1.0-r1 pymol-gui
)
```

Open the noVNC URL printed at startup to see the PyMOL desktop.

## Usage

Use `pymol-gui` for interactive work or `pymol -cq render.pml` to run a rendering script without a display.

### CLI And Headless Mode

Use CLI/headless mode for reproducible command-line work, scripts, and
rendering. The default wrapper runs upstream PyMOL with `-c` so it does not try
to connect to a desktop display.

Show TAFFISH wrapper help and version:

```sh
taf-pymol --help
taf-pymol --version
```

Pass option-leading arguments to the default upstream `pymol -c` command with
`--`:

```sh
taf-pymol -- -h
taf-pymol -- -q render.pml
taf-pymol -- model.pdb
```

Because this app uses TAFFISH command mode, the first non-option argument is an
executable inside the same container. Call `pymol` explicitly when you want the
upstream command name to be visible:

```sh
taf-pymol pymol -c -h
taf-pymol pymol -cq render.pml
taf-pymol pymol -c model.pdb
```

A tiny `render.pml` might look like:

```pml
load model.pdb
show cartoon
color cyan
png model.png, width=1200, height=900, ray=1
quit
```

Files in the current working directory are available through TAFFISH's normal
container mount behavior.

### Included Functionality

The container includes:

```text
pymol                 Open-Source PyMOL command
pymol-gui             TAFFISH helper for Xvfb + x11vnc + noVNC GUI startup
Python runtime         PyMOL Python package, Pmw, PyQt5, NumPy, mmtf
GUI/runtime stack      Xvfb, Openbox, x11vnc, websockify, noVNC
Movie export           ffmpeg for PyMOL movie export to formats such as MP4, WebM, MOV, and GIF
OpenGL/runtime libs    GLEW, GLUT, Mesa software OpenGL, freetype, libpng, XML, netCDF
```

### TAFFISH help

```sh
taf-pymol-v3.1.0-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/pymol/3.1.0-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Graphical Interface

Open a structure such as `model.pdb` in the desktop to inspect it. For a remote session, forward port `5801` over SSH and open the local URL.

### GUI Mode

Use GUI mode when you want to inspect or manipulate molecules interactively in
a browser. Map the noVNC port, then run `pymol-gui`.

Docker:

```sh
TAFFISH_CONTAINER_BACKEND=docker \
TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:5801:5801" \
taf-pymol pymol-gui
```

Podman:

```sh
TAFFISH_CONTAINER_BACKEND=podman \
TAFFISH_PODMAN_RUN_ARGS="-p 127.0.0.1:5801:5801" \
taf-pymol pymol-gui
```

`pymol-gui` prints this default browser URL when it starts:

```text
http://127.0.0.1:5801/vnc.html?autoconnect=1&resize=scale
```

If `5801` is already occupied, change both the host/container mapping and the
helper port:

```sh
TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:5802:5802" taf-pymol pymol-gui --port 5802
```

Useful GUI options:

```text
--port PORT        noVNC HTTP port inside the container
--vnc-port PORT    internal VNC port
--geometry WxH     virtual screen size, for example 1600x1000
--url-host HOST    host name shown in the printed browser URL
--host-port PORT   host port shown in the printed browser URL
--password PASS    require a VNC password
--no-password      no VNC password, the default
```

For SSH use, keep the service bound to `127.0.0.1` on the server and tunnel the
port:

```sh
ssh -L 5801:127.0.0.1:5801 user@server
```

Then open the printed `127.0.0.1` URL in your local browser. The container
cannot reliably know the server's public IP because servers may have multiple
addresses, NAT, or firewall rules.

Bind GUI ports carefully on shared machines. The default helper has no VNC
password when bound only to localhost; use `--password` for exposed or shared
access. Apptainer can run command-line/headless PyMOL, but browser GUI
forwarding is site-dependent because noVNC requires a long-running HTTP port.

## Inputs and Outputs

The rendering example reads a PDB structure and writes a PNG image. Files in the working directory are visible inside the container. Movie export supports MP4, WebM, MOV and GIF.

## Technical Details

Release: [v3.1.0-r1](https://github.com/taffish/pymol/tree/v3.1.0-r1) · [Package manifest](https://github.com/taffish/pymol/blob/a464d65bb51ac8b9fce33954bc7b29e6474e8b8e/taffish.toml) · Image: `ghcr.io/taffish/pymol:3.1.0-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [Open-Source PyMOL](https://github.com/schrodinger/pymol-open-source),
the open-source molecular visualization foundation of PyMOL.

This app packages Open-Source PyMOL `3.1.0`. It supports two usage modes:

```text
CLI/headless mode  default, reproducible scripts and image rendering
GUI mode           optional browser GUI through Xvfb, x11vnc, and noVNC
```

The default wrapper starts PyMOL in command-line mode with `-c`. Browser GUI
startup is provided by the in-container helper `pymol-gui`.

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install pymol
```

Install the exact release:

```sh
taf install pymol 3.1.0-r1
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>Boundaries</summary>

This app packages Open-Source PyMOL, not Schrodinger's commercial Incentive
PyMOL distribution. Licensing, plugin availability, bundled content, and
support differ from commercial PyMOL.

The GUI helper is intended for portable browser access to the PyMOL window. It
does not provide GPU-accelerated desktop OpenGL, persistent desktop sessions,
or a general-purpose remote desktop environment. For production interactive
work on local workstations, a native PyMOL install may still be preferable.

PyMOL movie export uses external encoders. This image includes `ffmpeg`, which
covers the main Movie Export paths in the GUI and `movie.produce` for MP4,
WebM, MOV, and GIF outputs. ImageMagick `convert` and legacy `mpeg_encode` are
not included because `ffmpeg` is the primary modern encoder path.

The GUI helper starts multiple child processes. Docker/Podman runs use `--init`
from the TAFFISH app tag so Ctrl-C and process cleanup behave more predictably.

</details>

<details>
<summary>Package</summary>

```text
name: pymol
command: taf-pymol
version: 3.1.0-r1
kind: tool
image: ghcr.io/taffish/pymol:3.1.0-r1
```

</details>

<details>
<summary>Container</summary>

The container is built from `docker/Dockerfile`. It starts from
`debian:12-slim`, downloads the official Open-Source PyMOL `v3.1.0` source
archive, verifies its SHA256 checksum, adds pinned `mmtf-cpp` headers, builds
PyMOL from source, and installs a pinned noVNC `v1.7.0` helper stack.

The image is intended for native:

```text
linux/amd64
linux/arm64
```

The smoke metadata checks:

```text
exist: pymol, pymol-gui, Python, ffmpeg, Xvfb, x11vnc, websockify, openbox
test:  PyMOL reports runtime version 3.1.0
test:  PyMOL help, pymol-gui help, and ffmpeg are available
test:  Python imports PyMOL, Pmw, PyQt5, and mmtf
test:  a tiny PDB can be rendered to PNG under Xvfb
test:  pymol-gui starts noVNC, serves vnc.html, and prints the browser URL
```

Smoke tests validate installation, version binding, Python/GUI dependencies,
headless rendering, ffmpeg availability for movie export, and noVNC startup.
They do not replace visual inspection of complex molecular scenes or scientific
validation of rendered structures.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: BSD-like.

### Upstream

- Homepage: <https://pymol.org/#opensource>
- Source: <https://github.com/schrodinger/pymol-open-source>
- Release source: <https://github.com/schrodinger/pymol-open-source/tree/v3.1.0>
- noVNC helper: <https://github.com/novnc/noVNC>
- License: BSD-like Open-Source PyMOL license
- Bundled GUI helper license: noVNC is primarily MPL-2.0
- Citation: The PyMOL Molecular Graphics System, Version 3.1.0, Schrodinger, LLC.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.

taf-pymol 3.1.0-r1

TAFFISH wrapper for Open-Source PyMOL molecular visualization.

Modes:
  GUI mode       browser-accessible PyMOL through Xvfb, x11vnc, and noVNC
  CLI/headless   default mode for scripts, command-line use, and rendering

Usage:
  taf-pymol [TAF-APP-OPTION]
  taf-pymol [PYMOL-OPTION] [PYMOL-ARGS...]
  taf-pymol [IN-CONTAINER-COMMAND] [ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

GUI mode:
  Docker:
    TAFFISH_CONTAINER_BACKEND=docker \
    TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:5801:5801" \
    taf-pymol pymol-gui

  Podman:
    TAFFISH_CONTAINER_BACKEND=podman \
    TAFFISH_PODMAN_RUN_ARGS="-p 127.0.0.1:5801:5801" \
    taf-pymol pymol-gui

  Open after startup:
    http://127.0.0.1:5801/vnc.html?autoconnect=1&resize=scale

  pymol-gui also prints this URL when it starts.

  Alternate port:
    TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:5802:5802" taf-pymol pymol-gui --port 5802

  SSH tunnel:
    ssh -L 5801:127.0.0.1:5801 user@server

  Useful options:
    --geometry WxH, --port PORT, --password PASS

CLI/headless mode:
  taf-pymol -- -h
  taf-pymol -- -q render.pml
  taf-pymol -- model.pdb
  taf-pymol pymol -c -h
  taf-pymol pymol -cq render.pml
  taf-pymol pymol -c model.pdb

Command-mode note:
  The default wrapper runs upstream pymol with -c. The first non-option
  argument is an executable inside the container, so use taf-pymol pymol-gui
  for GUI mode and taf-pymol pymol -c ... for explicit upstream PyMOL calls.

Notes:
  - This package is Open-Source PyMOL, not commercial Incentive PyMOL.
  - CLI/headless mode is the primary reproducible workflow surface.
  - GUI mode is a containerized noVNC session, not a native desktop app.
  - ffmpeg is included for PyMOL movie export.
  - Docker/Podman runs embed --init for more predictable Ctrl-C cleanup.
  - Use --password if exposing noVNC beyond localhost.
  - For SSH, open the printed 127.0.0.1 URL in your local browser after
    tunneling. The container cannot reliably know the server's public IP.

Container:
  image: ghcr.io/taffish/pymol:3.1.0-r1
  backends: apptainer, podman, docker
  platforms: linux/amd64, linux/arm64

Upstream:
  source: https://github.com/schrodinger/pymol-open-source
  license: BSD-like Open-Source PyMOL license

FROM debian:12-slim AS builder

ENV DEBIAN_FRONTEND=noninteractive

ARG PYMOL_VERSION=3.1.0
ARG PYMOL_SOURCE_SHA256=54306d65060bd58ed8b3dab1a8af521aeb4fd417871f15f463ff05ccb4e121fe
ARG MMTF_CPP_VERSION=1.1.0
ARG MMTF_CPP_SOURCE_SHA256=021173bdc1814b1d0541c4426277d39df2b629af53151999b137e015418f76c0
ARG NOVNC_VERSION=1.7.0
ARG NOVNC_SOURCE_SHA256=b1003a11b6e6e8d8f7f5e5586daae7f8ca651d8aee0aa155ff9ac841c48f52c6

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates \
      curl \
      build-essential \
      cmake \
      python3 \
      python3-dev \
      python3-mmtf \
      python3-numpy \
      python3-pip \
      python3-pmw \
      python3-pyqt5.qtopengl \
      python3-setuptools \
      python3-wheel \
      libfreetype6-dev \
      libglew-dev \
      libglm-dev \
      libglut-dev \
      libgxr-dev \
      libmsgpack-dev \
      libnetcdf-dev \
      libopengl-dev \
      libpng-dev \
      libxml2-dev \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /root

RUN set -eux; \
    mkdir -p /tmp/build; \
    curl -fsSLo /tmp/pymol.tar.gz "https://github.com/schrodinger/pymol-open-source/archive/refs/tags/v${PYMOL_VERSION}.tar.gz"; \
    echo "${PYMOL_SOURCE_SHA256}  /tmp/pymol.tar.gz" | sha256sum -c -; \
    tar -xzf /tmp/pymol.tar.gz -C /tmp/build; \
    mv "/tmp/build/pymol-open-source-${PYMOL_VERSION}" /tmp/build/pymol; \
    curl -fsSLo /tmp/mmtf-cpp.tar.gz "https://github.com/rcsb/mmtf-cpp/archive/refs/tags/v${MMTF_CPP_VERSION}.tar.gz"; \
    echo "${MMTF_CPP_SOURCE_SHA256}  /tmp/mmtf-cpp.tar.gz" | sha256sum -c -; \
    tar -xzf /tmp/mmtf-cpp.tar.gz -C /tmp/build; \
    cp -r "/tmp/build/mmtf-cpp-${MMTF_CPP_VERSION}"/include/mmtf* /tmp/build/pymol/include/; \
    cd /tmp/build/pymol; \
    python3 setup.py build install --home=/opt/pymol-install; \
    mkdir -p /opt/pymol-doc; \
    cp LICENSE README.md INSTALL /opt/pymol-doc/; \
    curl -fsSLo /tmp/novnc.tar.gz "https://github.com/novnc/noVNC/archive/refs/tags/v${NOVNC_VERSION}.tar.gz"; \
    echo "${NOVNC_SOURCE_SHA256}  /tmp/novnc.tar.gz" | sha256sum -c -; \
    mkdir -p /opt; \
    tar -xzf /tmp/novnc.tar.gz -C /opt; \
    mv "/opt/noVNC-${NOVNC_VERSION}" /opt/noVNC

FROM debian:12-slim

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates \
      curl \
      dbus-x11 \
      ffmpeg \
      fonts-dejavu-core \
      libfreetype6 \
      libglew2.2 \
      libgl1 \
      libgl1-mesa-dri \
      libglu1-mesa \
      libglut3.12 \
      libgomp1 \
      libgxr-0.15-0 \
      libmsgpackc2 \
      libnetcdf19 \
      libopengl0 \
      libpng16-16 \
      libxml2 \
      openbox \
      procps \
      python-is-python3 \
      python3 \
      python3-mmtf \
      python3-numpy \
      python3-pmw \
      python3-pyqt5.qtopengl \
      python3-websockify \
      websockify \
      x11vnc \
      xauth \
      xvfb \
 && rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/pymol-install/bin/pymol /usr/local/bin/pymol
COPY --from=builder /opt/pymol-install/lib/python/ /usr/local/lib/python3.11/dist-packages/
COPY --from=builder /opt/pymol-doc/ /usr/local/share/doc/pymol-open-source/
COPY --from=builder /opt/noVNC/ /opt/noVNC/
COPY docker/pymol-gui /usr/local/bin/pymol-gui

RUN set -eux; \
    chmod +x /usr/local/bin/pymol /usr/local/bin/pymol-gui; \
    command -v pymol; \
    command -v pymol-gui; \
    command -v ffmpeg; \
    command -v Xvfb; \
    command -v x11vnc; \
    command -v websockify; \
    command -v openbox; \
    ffmpeg -version | grep -F "ffmpeg version"; \
    python3 -c 'import pymol'; \
    printf 'from pymol import cmd\nprint("PYMOL_VERSION=" + cmd.get_version()[0])\nquit\n' > /tmp/pymol-version.py; \
    pymol -c -r /tmp/pymol-version.py 2>&1 | grep -F "PYMOL_VERSION=3.1.0"; \
    rm -f /tmp/pymol-version.py

WORKDIR /root

ENV LIBGL_ALWAYS_SOFTWARE=1
ENV QT_X11_NO_MITSHM=1
ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=pymol

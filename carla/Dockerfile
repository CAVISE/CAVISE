# syntax=docker/dockerfile:1

ARG CARLA_VERSION=1.0

FROM ubuntu:24.04 AS package

ARG CARLA_VERSION
ARG CARLA_SERVER_SHA256=01581e8c6ef48b10094ed564129c74028ba65c10f7cd048da78d8e022881be0c
ARG CARLA_SERVER_FILE

RUN apt-get update \
    && apt-get install --no-install-recommends -y \
        ca-certificates=20261130ubuntu0.24.04.* \
        curl=8.5.* \
    && rm -rf /var/lib/apt/lists/*

RUN --mount=type=bind,from=release,target=/release \
    if [ -n "${CARLA_SERVER_FILE}" ]; then \
        echo "Using cached CARLA release: ${CARLA_SERVER_FILE}"; \
        cp "/release/${CARLA_SERVER_FILE}" /tmp/carla.tar.gz; \
    else \
        echo "Downloading CARLA ${CARLA_VERSION} release"; \
        curl --fail --location --retry 3 \
            "https://downloads.carlasim.com/Linux/CARLA_${CARLA_VERSION}.tar.gz" \
            --output /tmp/carla.tar.gz; \
    fi \
    && printf '%s  /tmp/carla.tar.gz\n' "${CARLA_SERVER_SHA256}" > /tmp/carla-server.sha256 \
    && sha256sum --check /tmp/carla-server.sha256 \
    && mkdir /unpack \
    && tar -xzf /tmp/carla.tar.gz -C /unpack \
    && if [ -d "/unpack/Carla-${CARLA_VERSION}-Linux-Shipping" ]; then \
        mv "/unpack/Carla-${CARLA_VERSION}-Linux-Shipping" /package; \
       else mv /unpack /package; fi \
    && test -f /package/Tools/carla_pack.py \
    && test -f /package/CarlaUnreal.sh \
    && rm /tmp/carla.tar.gz

FROM ubuntu:24.04 AS default

ENV DEBIAN_FRONTEND=noninteractive

# CARLA runtime libraries and Ubuntu's Python 3.12.
RUN apt-get update \
    && apt-get install --no-install-recommends -y \
        ca-certificates=20261130ubuntu0.24.04.* \
        fontconfig=2.15.* \
        fonts-ubuntu=0.869+* \
        libomp5=1:18.0-* \
        libsdl2-2.0-0=2.30.* \
        libvulkan1=1.3.* \
        python3=3.12.* \
        python3-venv=3.12.* \
        xdg-user-dirs=0.18-* \
        xserver-xorg=1:7.7+* \
    && rm -rf /var/lib/apt/lists/* \
    && python3 -m venv /opt/venv

# Ubuntu's base image may already assign UID 1000 to its default user.
RUN if id ubuntu > /dev/null 2>&1; then userdel -r ubuntu; fi \
    && ! getent passwd 1000 \
    && groupadd --gid 1000 carla \
    && useradd --create-home --uid 1000 --gid 1000 carla \
    && install -d -o carla -g carla /workspace

COPY --from=package --chown=carla:carla /package/ /workspace/

ENV PATH="/opt/venv/bin:${PATH}" \
    HOME=/home/carla \
    OMP_PROC_BIND=FALSE \
    OMP_NUM_THREADS=48 \
    NVIDIA_DRIVER_CAPABILITIES=all \
    NVIDIA_VISIBLE_DEVICES=all

ARG CARLA_VERSION

COPY requirements.txt /tmp/carla-requirements.txt
COPY api/requirements.txt /tmp/carla-api-requirements.txt

RUN python -m pip install --no-cache-dir pip==26.0.1 \
    && python -m pip install --no-cache-dir \
        -r /tmp/carla-requirements.txt \
        /workspace/PythonAPI/carla/dist/carla-${CARLA_VERSION}-cp312-*x86_64.whl \
        -r /tmp/carla-api-requirements.txt

WORKDIR /workspace
USER 1000

FROM default AS extended

ARG CARLA_MAPS_ARCHIVE=${CARLA_VERSION}/AdditionalMaps_${CARLA_VERSION}.tar.gz
ARG CARLA_MAPS_SHA256=5ecf56da4652c664aa9fc2a0bdd21ee0bcb931a84d4f7175559af36234ae55a4

RUN --mount=type=bind,from=maps,source=${CARLA_MAPS_ARCHIVE},target=/tmp/AdditionalMaps.tar.gz \
    printf '%s  /tmp/AdditionalMaps.tar.gz\n' "${CARLA_MAPS_SHA256}" > /tmp/carla-maps.sha256 \
    && sha256sum --check /tmp/carla-maps.sha256 \
    && python Tools/carla_pack.py install /tmp/AdditionalMaps.tar.gz --server /workspace

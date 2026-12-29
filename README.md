# CAVISE Simulator

<p align="center">
  <img src="docs/images/CAVISE.png" alt="CAVISE — Connected & Automated Vehicle Simulation" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/CAVISE/CAVISE/releases"><img alt="Latest Release" src="https://img.shields.io/github/v/release/CAVISE/CAVISE?style=for-the-badge&amp;color=9BFFCE&amp;logo=github&amp;logoColor=D9E0EE&amp;labelColor=1E202B" /></a>
  <a href="https://github.com/CAVISE/CAVISE/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/CAVISE/CAVISE?style=for-the-badge&amp;color=9BFFCE&amp;logo=github&amp;logoColor=D9E0EE&amp;labelColor=1E202B" /></a>
  <a href="https://cavise.github.io/Documentation/"><img alt="Wiki &amp; documentation" src="https://img.shields.io/badge/Wiki-documentation-9BFFCE?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=D9E0EE&amp;labelColor=1E202B" /></a>
  <a href="#quick-start"><img alt="Quick start" src="https://img.shields.io/badge/Quick-start-9BFFCE?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=D9E0EE&amp;labelColor=1E202B" /></a>
  <a href="CONTRIBUTING.md"><img alt="Contributing" src="https://img.shields.io/badge/Contributing-guide-9BFFCE?style=for-the-badge&amp;logo=github&amp;logoColor=D9E0EE&amp;labelColor=1E202B" /></a>
  <a href="https://github.com/CAVISE/CAVISE/issues"><img alt="Report an issue" src="https://img.shields.io/badge/Report-an%20issue-9BFFCE?style=for-the-badge&amp;logo=github&amp;logoColor=D9E0EE&amp;labelColor=1E202B" /></a>
  <a href="https://github.com/CAVISE/CAVISE/actions/workflows/pull_request.yml"><img alt="Checks on main" src="https://img.shields.io/github/actions/workflow/status/CAVISE/CAVISE/pull_request.yml?branch=main&amp;event=push&amp;style=for-the-badge&amp;label=Checks&amp;logo=githubactions&amp;logoColor=D9E0EE&amp;labelColor=1E202B" /></a>
</p>

CAVISE brings driving, traffic, network simulation and cooperative perception
into one environment for connected and automated vehicle experiments.
Use YAML scenarios to configure vehicles and roadside units, run simulations,
collect sensor data and evaluate cooperative driving and perception.

This repository manages the workspace, component checkout and Docker services.
The simulation code lives in the individual component repositories.

## What you can do

- Simulate vehicles, sensors and roadside units in CARLA.
- Synchronize CARLA with SUMO for traffic co-simulation.
- Model vehicle communication with Artery, connected to OpenCDA through CAPI.
- Run cooperative perception with OpenCOOD models.
- Evaluate attacks against cooperative perception with AdvCP.
- Record simulation data, visualize predictions and inspect evaluation results.

## Components

| Component | Role |
| --- | --- |
| [CARLA](https://github.com/CAVISE/carla) | 3D world, vehicle physics and sensors. |
| [OpenCDA](https://github.com/CAVISE/OpenCDA) | Scenario orchestration, driving behavior, agent services and evaluation. |
| [SUMO](https://github.com/CAVISE/sumo) | Traffic simulation and assets for CARLA–SUMO co-simulation. |
| [Artery](https://github.com/CAVISE/artery) | Network simulation. CAPI exchanges data between Artery and OpenCDA. |
| [OpenCOOD](https://github.com/CAVISE/opencood) | Cooperative-perception models and multi-agent inference. |
| [Models](https://github.com/CAVISE/models) | Model checkpoints and AdvCP runtime assets, downloaded when needed. |
| [Scenario Manager](https://github.com/CAVISE/scenario-manager) | Web interface for preparing scenario configurations. |

## Quick start

This example runs a CARLA-only Town06 scenario with the minimal OpenCDA image.
For GPU and display setup, follow the
[installation guide in the wiki](https://cavise.github.io/Documentation/wiki/install-and-launch.html)
before building the containers.

### 1. Prepare the workspace

You need Git, Python 3.12, Docker with Compose v2, and an NVIDIA GPU with
container GPU access configured. On Linux, use NVIDIA Container Toolkit.
On Windows, use Docker Desktop with WSL2 integration and run the Bash commands
inside your WSL2 Linux distribution. CARLA runs on the Windows host.

Run these commands in a Linux or WSL2 terminal:

```bash
git clone https://github.com/CAVISE/CAVISE.git
cd CAVISE
python3 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
python setup.py
```

The setup script prompts you to choose a branch or tag for each component.
It clones OpenCDA, OpenCOOD, SUMO, Artery, Scenario Manager and CARLA into the workspace.
Existing component directories are left unchanged. To see the options for
selecting repositories and versions, run `python setup.py --help`.

Run all `./run.sh` commands from the CAVISE repository root.

### 2. Start CARLA and OpenCDA

Choose the instructions for your operating system.
Starting the containers prepares the environment. Start CARLA separately as
shown below, then leave its terminal running while you launch the scenario.

<details open>
<summary><strong>Linux</strong></summary>

Build and start the containers:

```bash
./run.sh build carla-extended opencda-minimal
./run.sh up carla-extended opencda-minimal
```

Enter the CARLA container and start the server:

```bash
docker exec -it carla bash
./CarlaUnreal.sh -quality-level=Low
```

Alternatively, use the [component APIs](#component-apis).
The current Compose services idle until you manually start an API or simulator.
Use one launch method at a time. Interactive shell access remains available.

In another host terminal, enter OpenCDA and run the scenario after CARLA is ready:

```bash
docker exec -it opencda bash
python opencda.py -t v2xp_datadump_town06_carla --carla-host carla --ticks 200
```

</details>

<details>
<summary><strong>Windows / WSL2</strong></summary>

Build and start OpenCDA from the CAVISE root in WSL2:

```bash
./run.sh build opencda-minimal
./run.sh up opencda-minimal
```

Install the Windows distribution of CARLA **1.0** as described in the wiki.
In PowerShell, open the extracted CARLA directory and start the server:

```powershell
.\CarlaUnreal.exe -quality-level=Low
```

After CARLA is ready, use another WSL2 terminal to enter OpenCDA and run the scenario:

```bash
docker exec -it opencda bash
python opencda.py -t v2xp_datadump_town06_carla --carla-host host.docker.internal --ticks 200
```

</details>

The runner loads `opencda/opencda/scenario_testing/config_yaml/v2xp_datadump_town06_carla.yaml`.
The `-t` argument omits the `.yaml` extension, and `--ticks 200` limits the run
to 200 simulation steps. This first run uses simulator ground truth for perception
and does not require model checkpoints.

### 3. Inspect results and stop

Evaluation output is written to `opencda/simulation_output/evaluation_outputs/`
on the host. Add `--record` to the scenario command when you want CARLA recordings
and sensor data under `opencda/simulation_output/data_dumping/`.

To stop the Linux containers, run this from the CAVISE root in a host terminal:

```bash
./run.sh stop carla-extended opencda-minimal
```

On Windows, stop CARLA in its PowerShell terminal and stop OpenCDA from WSL2:

```bash
./run.sh stop opencda-minimal
```

## Choose a CARLA image

Run these commands from the **CAVISE root on Linux/WSL**. Requires Docker Compose
2.22+, BuildKit, and host `curl` and `tar` for downloading additional maps.

| Target | Image (default version) | Included maps |
| --- | --- | --- |
| `carla` | `carla:1.0-default` | Maps from the main CARLA release package. |
| `carla-extended` | `carla:1.0-extended` | Main package plus additional maps, including Town06_Opt. |

Build and start the base image:

```bash
./run.sh build carla
./run.sh up carla
```

For additional maps and the Town06 quick start:

```bash
./run.sh build carla-extended opencda-minimal
./run.sh up carla-extended opencda-minimal
```

`build carla-extended` automatically downloads additional maps to
`carla/1.0/AdditionalMaps_1.0.tar.gz` and reuses that archive on later builds.
`up` starts the container; launch the CARLA server manually as shown above.
Both variants use the same `carla` container. After rebuilding or switching
variants, use `up` to apply the image.

To reuse a downloaded official server archive for either build target:

```bash
CARLA_SERVER_ARCHIVE="/path/to/CARLA_1.0.tar.gz" ./run.sh build carla
CARLA_SERVER_ARCHIVE="/path/to/CARLA_1.0.tar.gz" ./run.sh build carla-extended
```

The server archive must match the pinned official SHA-256. If no local archive
is selected, the Dockerfile downloads it from the official release URL.

To use your own matching maps archive instead of downloading it:

```bash
CARLA_MAPS_ARCHIVE="/path/to/my-maps.tar.gz" \
CARLA_MAPS_SHA256="$(cut -d ' ' -f 1 /path/to/my-maps.tar.gz.sha256)" \
  ./run.sh build carla-extended
./run.sh up carla-extended
```

The official CARLA 1.0 server and map archives have pinned SHA-256 values.
Downloads and cached maps are verified before use. For a custom pack, obtain
the checksum file from its producer and pass its expected digest as
`CARLA_MAPS_SHA256`, as above.

The archive path is needed only for building. To select a version, run
`export CARLA_VERSION=1.0` before both `build` and `up`. The default is `1.0`.
OpenCDA installs the CARLA Python API independently and can connect to a server
running on another host. Scenarios configured for `Town06_Opt` require the
extended image; `Town10HD_Opt` is included in the default image.

## Choose an OpenCDA image

Use the same target name with `./run.sh build` and `./run.sh up`.
Each target maps to the single `opencda` container.

| Target | Included features |
| --- | --- |
| `opencda-minimal` | Core OpenCDA for CARLA scenarios. |
| `opencda-protobuf` | Core OpenCDA and protobuf support for communication with Artery. |
| `opencda-coperception` | Core OpenCDA and OpenCOOD for models without custom CUDA extensions. |
| `opencda-cuda` | Core OpenCDA and OpenCOOD with custom CUDA extensions. |
| `opencda` | Full image with OpenCOOD, custom CUDA extensions and protobuf support. |

All targets use a CUDA runtime and require GPU access. For example, to prepare
cooperative perception with a model that does not need custom CUDA extensions:

```bash
./run.sh build opencda-coperception
./run.sh up opencda-coperception
```

## Documentation and next steps

The **[CAVISE wiki](https://cavise.github.io/Documentation/)** contains the full
guides for installation, scenario creation, CARLA–SUMO co-simulation, Artery,
cooperative perception, AdvCP attacks, model assets and troubleshooting.

For development setup, validation and pull requests, see
[CONTRIBUTING.md](CONTRIBUTING.md).

## Component APIs

By default, the containers wait for manual startup. To start all three APIs
automatically, follow the [Runner setup](#runtime-directories) below.
For manual startup, enter the required container and start its API:

```bash
# CARLA
docker exec -it carla bash
python -m api

# SUMO
docker exec -it sumo bash
python -m api

# OpenCDA
docker exec -it opencda bash
python -m api
```

### Runtime directories

From the CAVISE root on Linux or WSL2, create the private bind-mount directories
before starting services. Compose defaults to `.runner-state` and
`.runner-secrets` in the workspace. For new deployments, set both host paths
outside the workspace to keep state and credentials out of build contexts.

```bash
export CAVISE_RUNNER_STATE_ROOT="${PWD}-runtime/.runner-state"
export CAVISE_RUNNER_SECRETS_ROOT="${PWD}-runtime/.runner-secrets"
(
  umask 077
  mkdir -p "$CAVISE_RUNNER_STATE_ROOT"/{opencda,carla,sumo} \
    "$CAVISE_RUNNER_SECRETS_ROOT"
)
```

Each state directory must be writable by its service's runtime UID and GID.
By default CARLA and SUMO use 1000:1000, and `./run.sh` builds OpenCDA with
the invoking user's UID and GID. Verify the IDs against the built images
and adjust directory ownership as needed, keeping the directories private.
When relocating an existing deployment, stop its services and move the
existing state and secrets directories to the new paths before restarting.

### Prepared Runner API startup

A prepared Runner requires OpenCDA, CARLA and SUMO, including SUMO for cleanup
verification. Use component revisions that support the prepared Runner protocol.
See [OpenCDA](https://github.com/CAVISE/OpenCDA) and
[CARLA](https://github.com/CAVISE/carla) for their API documentation.

For enrollment, write the Manager-issued token to `token` in the configured
host secrets directory. Set the token file mode to `0600` and give OpenCDA's
runtime user access to the directory and file.

Export `CAVISE_REGISTRATION_ID`, `CAVISE_MANAGER_URL`, and
`CAVISE_RUNNER_API_URL` using the UUID and direct base URLs for the deployment.
Set the token path and enable the Runner from the workspace root.
Keep `CAVISE_RUNNER_ENABLED=1` set for subsequent `./run.sh` commands so
Compose includes `dc-configs/docker-compose.runner.yml`.

```bash
export CAVISE_RUNNER_ENABLED=1
export CAVISE_REGISTRATION_TOKEN_FILE=/run/secrets/runner/token
./run.sh build carla sumo opencda
./run.sh up carla sumo opencda
```

Use `carla-extended` in both commands when your scenarios require additional
maps. With the registration variables unset, OpenCDA restores any existing
registration from SQLite. To start an unbound node, use a fresh Runner state
directory and leave those variables unset. Manager can check the authenticated
status during enrollment. New tasks require a confirmed registration.

The OpenCDA API is published on host loopback port 8081 by default.
Set `CAVISE_RUNNER_PORT` to use a different loopback port. For a remote
Manager, configure an HTTPS reverse proxy to the published port and
advertise the proxy URL as `CAVISE_RUNNER_API_URL`. Manager must reach that
URL, and OpenCDA must reach `CAVISE_MANAGER_URL` from inside its container.
The adapter APIs are reachable on the Docker network.

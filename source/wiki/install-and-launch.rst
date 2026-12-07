Installation
============

Prepare the workspace once, then continue to :doc:`/getting-started/first-simulation`.
The Docker workflow uses Linux containers on both platforms. On Windows,
CARLA runs on the Windows host and the CAVISE commands run in Ubuntu under WSL2.

Platform Requirements
---------------------

The current CARLA image and OpenCDA client use **CARLA 1.0**. Keep the
server, Python client, and additional maps on the same release. The OpenCDA
images use Ubuntu 24.04 and CUDA 13.0.3. The host setup script needs Python
3.10 or newer.

The supplied Compose configuration requests an NVIDIA GPU. Install a driver
compatible with the image's CUDA runtime. Image builds, CARLA maps, and model
checkpoints require substantial disk space. Download only the components and
models needed for your experiment.

.. tab-set::
   :sync-group: os

   .. tab-item:: Linux
      :sync: linux

      Install Git, Python with venv support, Docker Engine with the Compose v2
      plugin, and the NVIDIA Container Toolkit. Follow the
      `Docker Engine installation guide <https://docs.docker.com/engine/install/ubuntu/>`_
      and `NVIDIA Container Toolkit guide <https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html>`_.

      CARLA runs in the ``carla`` container. GUI programs also need a working
      X11/XWayland display. See :doc:`troubleshooting` for display diagnostics.

   .. tab-item:: Windows
      :sync: windows

      Install WSL2 with Ubuntu and Docker Desktop. Enable Docker Desktop's
      WSL2 backend and integration with your Ubuntu distribution. Follow
      `Docker's GPU setup guide <https://docs.docker.com/desktop/features/gpu/>`_.

      In **Windows PowerShell**, check the WSL version:

      .. code-block:: powershell

         wsl --version
         wsl --list --verbose

      Install Git and Python with venv support inside Ubuntu. Keep the CAVISE
      checkout in the WSL filesystem, for example ``~/CAVISE``.

      Download the Windows server and matching Windows AdditionalMaps archive from the
      `CARLA 1.0 release <https://github.com/carla-simulator/carla/releases/tag/1.0>`_.
      Extract the server, then install the map pack from its root in PowerShell:

      .. code-block:: powershell

         python Tools/carla_pack.py install C:/Downloads/AdditionalMaps_1.0.tar.gz --server .

Check the host environment from **Linux Bash or Ubuntu in WSL2**:

.. code-block:: bash

   git --version
   python3 --version
   docker version
   docker compose version
   nvidia-smi

``docker version`` must report a reachable server. Host ``nvidia-smi`` alone
does not prove container GPU access. The first-run guide checks it inside
OpenCDA as well.

Clone the Workspace
-------------------

Run in **Linux Bash or Ubuntu in WSL2**:

.. code-block:: bash

   git clone https://github.com/CAVISE/CAVISE.git
   cd CAVISE
   python3 -m venv venv
   source venv/bin/activate
   python -m pip install -r requirements.txt
   python setup.py

Setup asks for a branch or tag for ``opencda``, ``opencood``, ``sumo``,
``artery``, and ``scenario-manager``. Choose compatible versions. The current
main branches use separate OpenCOOD and models repositories.

Existing directories are skipped. **Running setup again does not update an
existing checkout.** When upgrading, review local changes and update each
component deliberately. See :doc:`/reference/runtime` for selective setup and
version flags.

Workspace Paths
---------------

Run ``run.sh`` from the CAVISE root, where ``paths.conf`` resides. It loads
paths from that file and selects the appropriate Compose configuration.
The standard layout is:

.. code-block:: text

   CAVISE/
   ├── paths.conf
   ├── run.sh
   ├── carla/               # Dockerfile and downloaded additional maps
   ├── opencda/
   ├── opencood/
   ├── sumo/
   ├── artery/
   ├── scenario-manager/
   └── models/              # created when needed

``models`` is not cloned by setup. ``run.sh up`` prepares its bind-mount
directory. OpenCDA fetches requested bundles at runtime. See :doc:`/models`
for offline use and custom checkpoints.

.. _carla-images:

Build CARLA and Install Additional Maps
---------------------------------------

Run these commands in **Linux Bash, from the CAVISE root**. Requires Docker Compose
2.22+, BuildKit, and host ``curl`` and ``tar``. On Windows, use the Windows package
described above.

Build and start ``carla`` (``carla:1.0-default``) for maps from the main release
package:

.. code-block:: bash

   ./run.sh build carla
   ./run.sh up carla

For additional maps, including Town06_Opt, use ``carla-extended``
(``carla:1.0-extended``):

.. code-block:: bash

   ./run.sh build carla-extended opencda-minimal
   ./run.sh up carla-extended opencda-minimal

``build carla-extended`` automatically downloads additional maps to
``carla/1.0/AdditionalMaps_1.0.tar.gz`` and reuses the archive on later builds.
Both variants use the same ``carla`` container. Use ``up`` after rebuilding or switching
variants, then start the server manually as shown in
:doc:`/getting-started/first-simulation`.

To reuse an official server archive or supply a map pack, set the build variables
shown below. Both downloaded and cached official archives are checked against
their pinned SHA-256. For a custom pack, obtain the expected digest from its producer:

.. code-block:: bash

   CARLA_SERVER_ARCHIVE="/path/to/CARLA_1.0.tar.gz" ./run.sh build carla
   CARLA_MAPS_ARCHIVE="/path/to/my-maps.tar.gz" \
   CARLA_MAPS_SHA256="$(cut -d ' ' -f 1 /path/to/my-maps.tar.gz.sha256)" \
     ./run.sh build carla-extended
   ./run.sh up carla-extended

OpenCDA installs the Linux CPython 3.12 wheel from its requirements file and
verifies its SHA-256. Building OpenCDA alone downloads the client independently
of the server image. The default server includes ``Town10HD_Opt``.

Next: :doc:`/getting-started/first-simulation` builds only the images needed
for a CARLA/OpenCDA scenario.

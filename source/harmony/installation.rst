Harmony Installation
====================

Prepare Harmony once, then continue to :doc:`first-run`. Harmony runs in
Docker containers. CARLA runs separately and Harmony connects to it as a
client.

Requirements
------------

- Docker Engine with the Compose v2 plugin and BuildKit. On Windows, use
  Docker Desktop with the WSL2 backend.
- Git, ``curl`` and Python 3 on the host or in Ubuntu under WSL2. Python is
  used only to unpack the CARLA client and format JSON output.
- A CARLA 1.0 server. See :doc:`/wiki/install-and-launch` for the release
  packages and the additional maps. The default Harmony configuration expects
  CARLA on the machine that runs Docker, at port 2000.

The image builds download Python packages and the Temporal and Zenoh images,
so the first start needs network access.

Clone the Repository
--------------------

Run in **Linux Bash or Ubuntu in WSL2**:

.. code-block:: bash

   git clone https://github.com/CAVISE/harmony.git
   cd harmony

All commands on the Harmony pages run from this **Harmony repository root**
unless a step says otherwise.

Add the CARLA Client
--------------------

The Execution Worker image needs the CARLA 1.0 Python client for Linux and
Python 3.12. The build reads it from ``deploy/local/carla-sdk``. Download the
wheel used by CAVISE, check its digest and unpack it there:

.. code-block:: bash

   curl -fL -o /tmp/carla-1.0-cp312-cp312-linux_x86_64.whl \
     https://github.com/CAVISE/carla/releases/download/carla-1.0-python-api/carla-1.0-cp312-cp312-linux_x86_64.whl
   echo "d5c2058c7c08c7c2cac7396a9125db8a4557e5751b5bdf6d29ce03c4bf11e651  /tmp/carla-1.0-cp312-cp312-linux_x86_64.whl" \
     | sha256sum -c -
   python3 -m zipfile -e /tmp/carla-1.0-cp312-cp312-linux_x86_64.whl deploy/local/carla-sdk

``sha256sum`` must print ``OK``. The directory then contains
``carla.cpython-312-x86_64-linux-gnu.so``. Git ignores this directory.

To keep the client elsewhere, set ``CARLA_SDK_CONTEXT`` to that directory
before building.

Point Harmony to CARLA
----------------------

``deploy/local/harmony.yaml`` holds the deployment settings. Its
``environment.connections`` entry maps the participant ``carla`` to a CARLA
server:

.. code-block:: yaml

   environment:
     connections:
       - participant_id: carla
         host: host.docker.internal
         client_port: 2000

``host.docker.internal`` is the machine that runs Docker. Keep it when CARLA
runs there:

.. tab-set::
   :sync-group: os

   .. tab-item:: Linux
      :sync: linux

      Run the CARLA 1.0 server from the extracted Linux release on the host,
      for example ``./CarlaUnreal.sh -RenderOffScreen``. The Compose file maps
      ``host.docker.internal`` to the host gateway, and CARLA listens on all
      interfaces by default.

      The ``carla`` container of the CAVISE workspace does not publish its
      ports. To use it instead, see :ref:`harmony-cavise-carla`.

   .. tab-item:: Windows
      :sync: windows

      Run ``CarlaUnreal.exe`` from the extracted Windows release. Docker
      Desktop resolves ``host.docker.internal`` to the Windows host. Allow
      CARLA through the Windows firewall when Windows asks.

For a remote CARLA server, replace ``host`` with its address. See
:doc:`reference` for all settings. The API reads this file at startup. After
changing it on a running deployment, run
``docker compose -p harmony restart harmony-api`` from ``deploy/local``.

Start Harmony
-------------

Build the images and start the services in the background:

.. code-block:: bash

   cd deploy/local
   docker compose -p harmony up --build -d
   docker compose -p harmony ps

``-p harmony`` names the Compose project. The other pages use the same name.
The first build takes several minutes. ``ps`` should list ``harmony-api``,
``harmony-worker``, ``temporal`` and ``zenoh`` as running. Temporal reports
``healthy`` after a few seconds.

Check that the API answers. In a browser, open
`http://localhost:8000/docs <http://localhost:8000/docs>`_ to see the
interactive API description, or run:

.. code-block:: bash

   curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8000/openapi.json

The command prints ``200``. The Temporal web UI is at
`http://localhost:8233 <http://localhost:8233>`_. It shows one workflow per
run and helps when a run does not progress.

The API and the Temporal web UI are published only on ``127.0.0.1``. Zenoh
and the Temporal frontend are reachable only inside the Compose network. The
API also rejects requests whose ``Host`` is not ``localhost`` or
``127.0.0.1``.

Start the Archive Worker
------------------------

Recording, replay and resume need the Archive Worker. It belongs to the
``archive`` Compose profile and is not started by default:

.. code-block:: bash

   docker compose -p harmony --profile archive up --build -d

Archives are stored in the ``harmony-archives`` Docker volume. Skip this step
until you need :doc:`recording`.

Stop Harmony
------------

From ``deploy/local``:

.. code-block:: bash

   docker compose -p harmony --profile archive down

``down`` removes the containers but keeps the archive volume. The Temporal
development server keeps run history in memory, so earlier run IDs are no
longer known after a restart. Release active runs before stopping Harmony.

.. _harmony-cavise-carla:

Use the CAVISE CARLA Container
------------------------------

On Linux, the ``carla`` container started by ``./run.sh up carla`` or
``./run.sh up carla-extended`` in the
CAVISE workspace is attached to a separate Docker network and does not publish
port 2000. Connect the Execution Worker to that network instead.

Find the network name:

.. code-block:: bash

   docker network ls --filter name=highly_accurate_network

With the default CAVISE layout it is ``dc-configs_highly_accurate_network``.
Create ``deploy/local/compose.cavise.yaml`` with that name:

.. code-block:: yaml

   services:
     harmony-worker:
       networks: [default, cavise]

   networks:
     cavise:
       external: true
       name: dc-configs_highly_accurate_network

Set ``host: carla`` in ``deploy/local/harmony.yaml``, start CARLA inside its
container as shown in :ref:`start-carla`, then start Harmony with both files
from ``deploy/local``:

.. code-block:: bash

   docker compose -p harmony -f compose.yaml -f compose.cavise.yaml up --build -d

Pass the same ``-f`` options to later ``up`` and ``down`` commands.

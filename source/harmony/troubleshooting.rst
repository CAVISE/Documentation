Harmony Troubleshooting
=======================

First find where the run stops: in the API, before the world is built, while
it is built, during the simulation or during cleanup. The run status and the
container logs answer most questions. Run the commands below from
``deploy/local`` unless a step says otherwise.

.. code-block:: bash

   docker compose -p harmony ps
   docker compose -p harmony logs --tail 100 harmony-api
   docker compose -p harmony logs --tail 100 harmony-worker

For a run, print the phase, the stage and the issues:

.. code-block:: bash

   curl -s "http://127.0.0.1:8000/v1/runs/$RUN_ID" | python3 -c '
   import json, sys
   s = json.load(sys.stdin)
   print(s["phase"], s.get("initialization_progress"))
   for issue in s.get("issues", []):
       print(issue)
   '

The Temporal web UI at `http://localhost:8233 <http://localhost:8233>`_ shows
the history of each run. The workflow ID is ``harmony-execution-`` followed by
the SHA-256 of the run ID.

The Image Build Fails
---------------------

**The worker build cannot find carla_sdk or copies nothing.** The CARLA
client is missing from ``deploy/local/carla-sdk``. Repeat the steps in
:doc:`installation`.

**A download fails.** The builds fetch Python packages and base images. Check
the network and proxy settings of Docker.

The API Does Not Answer
-----------------------

**The API container is not running.** ``harmony-api`` is missing from
``docker compose ps``. Read its log. An error about
``harmony.yaml`` means the settings file is invalid: the API rejects unknown
keys and wrong types at startup.

**Run requests return HTTP 503.** The response is
``Execution service is unavailable.`` The API cannot reach
Temporal or Zenoh. Check that ``temporal`` is ``healthy`` and ``zenoh`` is
running, then retry. Validation still works in this state, because it does
not need Temporal.

**The browser shows a host error.** The response is ``Invalid host header``.
Open the API as
``localhost`` or ``127.0.0.1``. Other host names are rejected.

The Run Is Rejected
-------------------

**HTTP 422 with a list of issues.** The scenario or the run settings are
invalid. :doc:`scenarios` and :doc:`run-settings` explain the codes and
messages.

**HTTP 409 because the server is taken.** The message reads
``Resource ... is owned by run ...``. Another run holds the CARLA server.
Release that run:

.. code-block:: bash

   curl -s -X POST "http://127.0.0.1:8000/v1/runs/<owner run ID>/release"

The Run Stays in ``preparing``
------------------------------

**No progress at all.** The Execution Worker is not running or cannot reach
Temporal. Check ``harmony-worker`` in ``docker compose ps`` and its log. The
worker restarts automatically after a failure.

**A runtime fails the availability check.** The stage is ``check_runtimes``
and a runtime is ``failed``. The reason
names the problem:

- no reply: the runtime container is not running, uses another
  ``HARMONY_RUNTIME_ID``, or is not on the ``harmony_default`` network;
- ``Unsupported service type``: the runtime has no service registered for that
  ``application_type``. See :doc:`custom-service`;
- ``Unsupported service configuration or input count``: a service declares
  more than one input.

**The archive does not start.** The stage is ``start_archive``. Recording is
enabled but the Archive
Worker does not answer. Start it with the ``archive`` profile, or disable
recording.

The Run Fails During Initialization
-----------------------------------

**CARLA cannot be reached.** The run fails in ``initializing`` with a
connection error. Check that the CARLA server is running, that the ``host``
in ``harmony.yaml`` is reachable from the worker container, and that port
2000 is open. On Windows, allow CARLA through the firewall. On Linux with the
CAVISE CARLA container, see :ref:`harmony-cavise-carla`.

**The CARLA versions do not match.** The issue reads
``CARLA 1.0 required; client=..., server=...``. The server or the client
in ``deploy/local/carla-sdk`` is not CARLA 1.0. Use matching 1.0 releases.

**The map is missing.** Install the map in the CARLA server, or choose
another ``town``. Town10HD_Opt is part of the default package. Other maps may
need the additional maps package.

**A timeout while loading the map or spawning.** Increase ``carla_connect``
and ``batch`` in the run settings, for example to ``120s`` and ``300s``. See
:doc:`run-settings`.

**An actor cannot be spawned.** The ``tasks`` list and ``issues`` name the
task and the failed items. A spawn fails when the pose collides with a
building, an object or another actor. Correct the pose in the scenario.

The Simulation Fails
--------------------

**The run hit a limit.** ``stop_reason`` is ``limit`` or ``timeout``. The run
reached
``limits.max_ticks``, ``limits.max_wall_seconds`` or
``timeouts.active_wall``. Raise the limit or check why the goal is not
reached.

**The simulation failed.** ``stop_reason`` is ``failed``. A service failed, a
runtime stopped, or a
command was not confirmed by CARLA. Read the ``issues`` and the runtime log:

.. code-block:: bash

   docker compose -p harmony-edge -f deploy/runtime/compose.yaml logs --tail 100

Run this from the **Harmony repository root**, with the runtime variables
exported as in :doc:`services-run`.

**A simulated run fails while preparing.** A ``simulate`` run ends as
``failed`` in ``preparing``. The world or Traffic Manager
is asynchronous. Remove ``sync_mode: false`` from the scenario.

Cleanup Does Not Finish
-----------------------

**Cleanup is pending.** ``cleanup_pending`` is ``true``. Some resources could
not be released,
for example because CARLA was unreachable. Fix the cause and send another
release request. Each request retries the cleanup.

**The run keeps the server after an unconfirmed failure.** The run is
``failed`` with an ``..._UNCONFIRMED`` issue and still holds the server.
Harmony could not confirm what happened in CARLA, for example
because a worker stopped during a tick. It keeps the reservation on purpose
and never finishes such a run by itself, so that no other run uses a world in
an unknown state. Restart the CARLA server to remove leftover actors, then
restart Harmony from ``deploy/local``:

.. code-block:: bash

   docker compose -p harmony --profile archive down
   docker compose -p harmony up -d

Add ``--profile archive`` to ``up`` if you use the Archive Worker. The
Temporal development server keeps no history, so the reservation is
dropped.

The Archive Is Incomplete
-------------------------

``archive_status`` is ``incomplete`` when the Archive Worker was not running,
lost its lease, or could not write a record. Check
``docker compose -p harmony --profile archive logs harmony-archive``. The
simulation result is not affected, and the recorded part of the archive can
still be read.

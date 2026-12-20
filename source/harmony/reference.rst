Harmony API and Configuration
=============================

This page lists the HTTP endpoints, the run status fields, the deployment
settings and the environment variables of Harmony. The running API also
describes itself: open `http://localhost:8000/docs <http://localhost:8000/docs>`_
for the interactive description or download ``/openapi.json``.

HTTP API
--------

All endpoints are under ``/v1`` on port 8000.

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Endpoint
     - Purpose
   * - ``POST /v1/config/validate``
     - Merge, check and compile a scenario without starting a run. Returns
       ``{"valid": true, "issues": [...]}``.
   * - ``POST /v1/runs``
     - Validate a scenario and start a run. Returns HTTP 202 with
       ``run_id``, ``issues`` and a ``Location`` header that points to the
       run status.
   * - ``GET /v1/runs/{run_id}``
     - Current status of a run.
   * - ``POST /v1/runs/{run_id}/cancel``
     - Cancel a run that is still preparing, initializing or active. A run in
       ``ready`` must be released instead, and cancel returns HTTP 409.
   * - ``POST /v1/runs/{run_id}/release``
     - Stop a ``ready`` or ``active`` run and release its resources. Repeat it
       to retry a cleanup that did not complete.
   * - ``GET /v1/archives``
     - List archives. Query: ``offset``, ``limit`` (1 to 100).
   * - ``GET /v1/archives/{run_id}/checkpoints``
     - List the checkpoints of an archive. Query: ``offset``, ``limit``.
   * - ``GET /v1/archives/{run_id}/replay``
     - Recorded messages of an inclusive tick range of at most 1000 ticks.
       Query: ``first_tick``, ``last_tick``, ``include_observation``.
   * - ``POST /v1/archives/{run_id}/resume``
     - Start a new run from a checkpoint. Query: one of ``checkpoint_id``,
       ``tick`` or ``at_or_before_time_ns``, or none for the latest.

``cancel`` and ``release`` return HTTP 202 when the request is accepted. The
work itself continues in the background. Follow it in the run status.

Request Bodies
~~~~~~~~~~~~~~

``validate``, ``runs`` and ``resume`` accept two body formats:

- ``multipart/form-data`` with one ``scenario`` file, any number of ``base``
  files, an optional ``run`` file, and, for ``runs`` only, an optional
  ``save_as`` catalog name. The YAML files together may not exceed the size
  limit, and ``run`` is at most 8 KiB.
- ``application/json`` with a stored scenario:
  ``{"source_type": "stored", "catalog_name": "...", "revision_number": 1}``.
  See :doc:`scenarios`.

Errors
~~~~~~

Errors are returned as ``{"detail": ...}``. ``detail`` is a message or, for
scenario problems, the list of issues described in :doc:`scenarios`.

.. list-table::
   :header-rows: 1
   :widths: 14 86

   * - Status
     - Meaning
   * - 400
     - Malformed multipart body.
   * - 403
     - Cross-origin browser request.
   * - 404
     - Unknown run ID or archive.
   * - 409
     - The CARLA server is reserved by another run, the run is in a state
       that does not allow the request, or the archive is corrupt.
   * - 413
     - The body, the files or the replay range is too large.
   * - 415
     - The body is neither ``multipart/form-data`` nor ``application/json``.
   * - 422
     - Invalid scenario, run settings, fields or query parameters.
   * - 503
     - Temporal, the scenario catalog or the Archive Worker is not
       available.

Run Status
----------

``GET /v1/runs/{run_id}`` returns:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Field
     - Content
   * - ``phase``
     - Lifecycle phase. See below.
   * - ``initialization_progress``
     - Current or failed initialization ``stage``, its time budget, and the
       availability of each assigned runtime under ``runtimes``.
   * - ``tasks``
     - Initialization tasks with their phase and item counts.
   * - ``issues``
     - Problems found while running, with a code and a message.
   * - ``current_tick``, ``current_sim_time_ns``
     - Latest confirmed tick and its simulation time.
   * - ``stop_reason``
     - Why the simulation stopped: ``goal``, ``end_tick``, ``end_sim_time``,
       ``stopped``, ``limit``, ``timeout``, ``failed`` or ``cancelled``.
   * - ``archive_status``
     - ``recording``, ``complete``, ``incomplete``, or ``null`` without
       recording.
   * - ``effective_settings``
     - The run settings Harmony applied, including defaults.
   * - ``cleanup_result``, ``cleanup_pending``
     - Result of the resource release. ``cleanup_pending: true`` after a
       failed cleanup means the run waits for another release request.
   * - ``origin``
     - For a resumed run, the parent run and checkpoint.

.. list-table::
   :header-rows: 1
   :widths: 22 78

   * - Phase
     - Meaning
   * - ``preparing``
     - The run reserves CARLA, checks its runtimes and starts the archive.
   * - ``initializing``
     - The world is being built.
   * - ``ready``
     - The world is built and kept until release. Used by
       ``initialize_only`` runs.
   * - ``active``
     - The simulation is running.
   * - ``cancelling``
     - A cancel request is being handled.
   * - ``releasing``
     - Resources are being released.
   * - ``completed``
     - The simulation reached its stop condition and was cleaned up.
   * - ``released``
     - The run was released on request and cleaned up.
   * - ``cancelled``
     - The run was cancelled and cleaned up.
   * - ``failed``
     - The run failed. ``issues`` explains why.

A final phase means Harmony has stopped working on the run. Check
``cleanup_pending`` to see whether every resource was released.

Deployment Settings
-------------------

The API reads ``harmony.yaml`` from the path in ``HARMONY_CONFIG``. In the
local deployment it is ``deploy/local/harmony.yaml``. The file has three
sections:

.. code-block:: yaml

   environment:
     connections:
       - participant_id: carla
         host: host.docker.internal
         client_port: 2000
     runtime_instances: [edge]
     runtime_assignments:
       - {service_instance_id: observer, runtime_instance_id: edge}

   execution_policy:
     batch_size: 256
     max_parallel_batches: 2
     timeout_ns: 60000000000

   archive:
     queue: harmony-archive
     archive_root: /var/lib/harmony/archives
     backend: harmony_archive.live:LiveArchive

``environment.connections`` (one entry per CARLA server):

.. list-table::
   :header-rows: 1
   :widths: 30 52 18

   * - Field
     - Meaning
     - Default
   * - ``participant_id``
     - Name used by ``world.participant_id`` in scenarios.
     - required
   * - ``host``
     - Host name or address of the CARLA server.
     - ``carla``
   * - ``client_port``
     - CARLA RPC port.
     - ``2000``
   * - ``traffic_manager_port``
     - Port of the Traffic Manager started by the Execution Worker.
     - ``8000``
   * - ``timeout_ns``
     - Timeout of one CARLA client operation, in nanoseconds.
     - 30 s

``environment.runtime_instances`` and ``environment.runtime_assignments``
declare the Agent Runtimes and assign every service ``instance_id`` to one.
See :ref:`harmony-runtime-assignments`.

``execution_policy`` sets the initialization batching: ``batch_size`` items
per request to CARLA, ``max_parallel_batches`` requests at a time, and
``timeout_ns`` as the time budget of one initialization task.
``failure_policy`` is ``stop_plan`` by default: a failed required item stops
the initialization.

``archive`` configures the Archive Worker and is read by the API and the
Archive Worker:

.. list-table::
   :header-rows: 1
   :widths: 26 56 18

   * - Field
     - Meaning
     - Default
   * - ``queue``
     - Temporal task queue of the Archive Worker.
     - ``harmony-archive``
   * - ``archive_root``
     - Directory where archives are written.
     - required
   * - ``backend``
     - Recording backend. Without it, the Archive Worker serves existing
       archives but does not record.
     - none
   * - ``lease_seconds``
     - How long a recording stays owned without renewal.
     - ``60``
   * - ``drain_seconds``
     - How long the recorder waits for late messages when a run ends.
     - ``5``

Every key is validated. A misspelled key stops the API at startup.

Environment Variables
---------------------

.. list-table::
   :header-rows: 1
   :widths: 34 26 40

   * - Variable
     - Used by
     - Meaning
   * - ``HARMONY_CONFIG``
     - API
     - Path of ``harmony.yaml``.
   * - ``HARMONY_TEMPORAL_ADDRESS``
     - API, workers
     - Temporal address, ``temporal:7233`` locally.
   * - ``HARMONY_TASK_QUEUE``
     - API, Execution Worker
     - Temporal task queue for runs, ``harmony`` locally.
   * - ``HARMONY_ZENOH_ENDPOINT``
     - API, workers, runtimes
     - Zenoh router endpoint, ``tcp/zenoh:7447`` locally.
   * - ``HARMONY_DATABASE_URL``
     - API
     - SQLite or PostgreSQL URL of the scenario catalog. Unset disables the
       catalog.
   * - ``HARMONY_RUNTIME_ID``
     - Agent Runtime
     - ID of the runtime, as used in ``runtime_assignments``.
   * - ``HARMONY_RUN_ID``
     - Agent Runtime
     - Optional. Serve only this run.
   * - ``CARLA_SDK_CONTEXT``
     - Image build
     - Directory with the CARLA Python client. Default
       ``deploy/local/carla-sdk``.

Ports
-----

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Port
     - Service
   * - 8000
     - Harmony API, published on ``127.0.0.1``.
   * - 8233
     - Temporal web UI, published on ``127.0.0.1``.
   * - 7447
     - Zenoh router, inside the Compose network only.
   * - 7233
     - Temporal frontend, inside the Compose network only.
   * - 2000
     - CARLA RPC, on the CARLA host.

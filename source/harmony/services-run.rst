Drive a Vehicle with Services
=============================

Run a synchronous simulation in which two services drive a vehicle to a goal,
and record the run. Complete :doc:`first-run` first. This page reuses its
``harmony_status`` helper.

The scenario adds three things to the first run:

- a connected vehicle ``car-49`` with an IMU sensor;
- two services on that vehicle: ``observer`` reads the IMU and publishes the
  forward acceleration, ``pilot`` reads the acceleration and publishes a
  throttle command;
- a completion goal: the run ends when ``car-49`` is within 1 m of the point
  ``(40, 137.58)``, 10 m ahead of its start.

The services run in an Agent Runtime with the ID ``edge``. Harmony advances
the world one 50 ms step at a time and applies the pilot's command before each
step.

Read the Files
--------------

The example uses four files from ``tests/scenarios/town10_observation``.

``recorded_goal.yaml`` is the scenario. It is uploaded over
``observation.yaml``, which serves as its base. The scenario switches the
world and Traffic Manager to synchronous mode, defines the IMU, and sets the
goal:

.. code-block:: yaml

   world:
     physics: {sync_mode: true, fixed_delta_ns: 50000000}
   traffic_manager: {sync_mode: true}
   sensor_definitions:
     imu: {sensor_type: imu, blueprint: sensor.other.imu}
   completion_goal:
     type: vehicle_reaches_point
     entity: car-49
     point: {x: 40, y: 137.58}
     radius_m: 1

In its entity list, ``car-49`` becomes a ``cav`` with the sensor and the two
services:

.. code-block:: yaml

   - entity_type: cav
     entity_id: car-49
     blueprint: vehicle.tesla.model3
     autopilot_enabled: false
     pose: {position: {x: 30, y: 137.52, z: 0.5}, rotation: {roll: 0, pitch: 0, yaw: 0.34}}
     sensors:
       - sensor_id: imu
         definition_id: imu
         pose: {position: {x: 0, y: 0, z: 0}, rotation: {roll: 0, pitch: 0, yaw: 0}}
     applications:
       - application_type: imu_observer
         instance_id: observer
         inputs: [{name: sample, schema_id: harmony/imu/flu/v1, source: {sensor_id: imu}}]
         outputs: [{name: acceleration, schema_id: harmony/forward-acceleration-mps2/v1}]
       - application_type: straight_pilot
         instance_id: pilot
         inputs: [{name: acceleration, schema_id: harmony/forward-acceleration-mps2/v1,
                   source: {instance_id: observer, port: acceleration}}]
         outputs: [{name: command, schema_id: harmony/vehicle-control/v1, vehicle_control: true}]

Lists are replaced as a whole when files are merged. This is why the scenario
repeats the complete entity list of the base. See :ref:`harmony-merge`.

``run.yaml`` holds the run settings. It enables recording and stops the run at
the scenario goal:

.. code-block:: yaml

   recording: {enabled: true}
   execution: {batch_size: 60, max_parallel_batches: 1}
   timeouts: {carla_connect: 120s, batch: 300s, active_wall: 300s, cleanup: 120s}
   stop: {when: scenario_goal}

``harmony_goal.yaml`` is a deployment settings file. In addition to the CARLA
connection, it declares the runtime ``edge`` and assigns both services to it:

.. code-block:: yaml

   environment:
     connections:
       - participant_id: carla
         host: host.docker.internal
         client_port: 2000
     runtime_instances: [edge]
     runtime_assignments:
       - {service_instance_id: observer, runtime_instance_id: edge}
       - {service_instance_id: pilot, runtime_instance_id: edge}

``compose.goal.yaml`` mounts ``harmony_goal.yaml`` into the API container in
place of ``deploy/local/harmony.yaml``.

If you changed the CARLA ``host`` during installation, make the same change in
``harmony_goal.yaml``.

Restart Harmony with the Example Settings
-----------------------------------------

Run in **Linux Bash or Ubuntu in WSL2**, from ``deploy/local``. Start Harmony
with the override file and the Archive Worker:

.. code-block:: bash

   docker compose -p harmony -f compose.yaml \
     -f ../../tests/scenarios/town10_observation/compose.goal.yaml \
     --profile archive up --build -d
   docker compose -p harmony --profile archive ps

``harmony-archive`` joins the services listed in the first run. Compose
recreates the API with the new settings file.

Start the Agent Runtime
-----------------------

The runtime image contains the Harmony contracts and the Agent Runtime with
the reference services ``imu_observer`` and ``straight_pilot``. From the
**Harmony repository root**, build it and start one runtime with the ID
``edge``:

.. code-block:: bash

   docker build -f deploy/runtime/Dockerfile -t harmony-runtime:local .
   export RUNTIME_IMAGE=harmony-runtime:local RUNTIME_NETWORK=harmony_default \
     HARMONY_ZENOH_ENDPOINT=tcp/zenoh:7447 HARMONY_RUNTIME_ID=edge
   docker compose -p harmony-edge -f deploy/runtime/compose.yaml up -d
   docker compose -p harmony-edge -f deploy/runtime/compose.yaml ps

``harmony_default`` is the Docker network of the ``harmony`` Compose project.
The runtime joins it to reach the Zenoh router at ``tcp/zenoh:7447``. Keep
these variables exported in this terminal: the later ``logs`` and ``down``
commands for the runtime read the same file.

Without ``HARMONY_RUN_ID``, the runtime accepts assignments for any run. Set
it to serve a single run only.

Validate and Start the Run
--------------------------

From the **Harmony repository root**, validate the files. The scenario comes
first, the base second and the run settings third:

.. code-block:: bash

   S=tests/scenarios/town10_observation
   curl -s -X POST http://127.0.0.1:8000/v1/config/validate \
     -F scenario=@$S/recorded_goal.yaml -F base=@$S/observation.yaml -F run=@$S/run.yaml

The response is ``{"valid":true,"issues":[]}``. Submit the same files:

.. code-block:: bash

   curl -s -X POST http://127.0.0.1:8000/v1/runs \
     -F scenario=@$S/recorded_goal.yaml -F base=@$S/observation.yaml -F run=@$S/run.yaml \
     | tee /tmp/harmony-run.json
   RUN_ID=$(python3 -c 'import json; print(json.load(open("/tmp/harmony-run.json"))["run_id"])')
   echo "$RUN_ID"

Follow the Run
--------------

Call ``harmony_status "$RUN_ID"`` every few seconds. The output moves through
these states:

.. list-table::
   :header-rows: 1
   :widths: 34 66

   * - Output
     - Meaning
   * - ``preparing check_runtimes``
     - Harmony asks runtime ``edge`` whether it can host ``observer`` and
       ``pilot``.
   * - ``preparing start_archive``
     - The Archive Worker opens the archive of the run.
   * - ``initializing execute_tasks``
     - The worker loads the map and spawns the actors.
   * - ``initializing confirm_initial_frame``
     - Harmony confirms the first frame of the built world.
   * - ``active initialized 12 None``
     - The simulation runs. The third value is the latest confirmed tick.
   * - ``releasing initialized 40 goal``
     - The goal is reached. Harmony releases the resources.
   * - ``completed initialized 40 goal``
     - The run is finished and cleaned up.

The exact tick numbers depend on the vehicle dynamics. In the CARLA window,
``car-49`` accelerates along the road while the other actors move in step
with it.

The full status shows how the runtime was checked and whether the archive is
complete:

.. code-block:: bash

   curl -s "http://127.0.0.1:8000/v1/runs/$RUN_ID" | python3 -c '
   import json, sys
   s = json.load(sys.stdin)
   print("runtimes:", (s.get("initialization_progress") or {}).get("runtimes"))
   print("archive:", s.get("archive_status"))
   '

``runtimes`` lists ``edge`` with the state ``available``. ``archive`` is
``complete`` once the archive is sealed. Keep ``RUN_ID``: :doc:`recording`
replays this run and resumes it from a checkpoint.

When the Run Fails
------------------

- **The runtime is not available.** The status shows the runtime as
  ``failed`` with a reason, and the run fails before CARLA is touched. Check
  that the runtime container is running and joined ``harmony_default``, and
  read its log with
  ``docker compose -p harmony-edge -f deploy/runtime/compose.yaml logs``.
- **The archive is incomplete.** The simulation still runs, but
  ``archive_status`` ends as ``incomplete``. Check that ``harmony-archive`` is
  running.
- **A timeout.** ``run.yaml`` sets the budgets. See :doc:`run-settings`.

See :doc:`troubleshooting` for more cases.

Return to the Default Settings
------------------------------

Stop the runtime from the **Harmony repository root**, in the terminal with
the exported variables. Then restart Harmony without the override file from
``deploy/local``:

.. code-block:: bash

   docker compose -p harmony-edge -f deploy/runtime/compose.yaml down
   cd deploy/local
   docker compose -p harmony --profile archive up -d

Next: :doc:`recording` works with the archive of this run.
:doc:`custom-service` shows how to write your own service.

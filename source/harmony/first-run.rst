Harmony First Run
=================

Build a populated Town10 world with Harmony, look at it in CARLA and release
it. Complete :doc:`installation` first. This run uses no services and no
recording. It takes a few minutes.

The scenario is ``tests/scenarios/town10_observation/observation.yaml`` from
the Harmony repository. It loads ``Town10HD_Opt`` and spawns 50 cars and 90
pedestrians. The cars are driven by CARLA Traffic Manager and the pedestrians
walk to their destinations.

Start CARLA
-----------

Start the CARLA 1.0 server and keep it running:

.. tab-set::
   :sync-group: os

   .. tab-item:: Linux
      :sync: linux

      In **Linux Bash**, from the extracted CARLA release:

      .. code-block:: bash

         ./CarlaUnreal.sh -quality-level=Low

   .. tab-item:: Windows
      :sync: windows

      In **Windows PowerShell**, from the extracted CARLA release:

      .. code-block:: powershell

         .\CarlaUnreal.exe -quality-level=Low

The default CARLA package includes ``Town10HD_Opt``. Check that Harmony is
running with ``docker compose -p harmony ps`` in ``deploy/local``.

Read the Scenario
-----------------

Open ``observation.yaml``. The first lines describe the world:

.. code-block:: yaml

   scenario_info: {source_name: observation.yaml, schema_version: "1.0"}
   world:
     participant_id: carla
     map_source: {map_source_type: installed_town, town: Town10HD_Opt}
     physics: {sync_mode: false}
   traffic_manager: {sync_mode: false, global_speed_perc: 0}

``participant_id: carla`` refers to the CARLA connection in
``deploy/local/harmony.yaml``. ``sync_mode: false`` lets CARLA run freely, so
the world stays alive while the run waits. ``global_speed_perc: 0`` makes the
cars drive at the speed limit.

The ``objects.entities`` list declares every actor with a stable ID, a CARLA
blueprint and a pose:

.. code-block:: yaml

   - {entity_type: background_vehicle, entity_id: car-01, blueprint: vehicle.mini.cooper,
      pose: {position: {x: 15, y: -67.9, z: 0.5}, rotation: {roll: 0, pitch: 0, yaw: 180}}}
   - {entity_type: walker, entity_id: ped-01, blueprint: "walker.pedestrian.*",
      pose: {position: {x: -31, y: -50, z: 1.2}, rotation: {roll: 0, pitch: 0, yaw: 0}},
      destination: {x: -8, y: -50, z: 0.15}}

The scenario has no completion goal. Without a goal or run settings, Harmony
only initializes the world and keeps it until you release it. :doc:`scenarios`
describes all fields.

Validate the Scenario
---------------------

Run in **Linux Bash or Ubuntu in WSL2**, from the **Harmony repository
root**:

.. code-block:: bash

   curl -s -X POST http://127.0.0.1:8000/v1/config/validate \
     -F scenario=@tests/scenarios/town10_observation/observation.yaml

The response is:

.. code-block:: json

   {"valid":true,"issues":[]}

Validation merges, checks and compiles the scenario without contacting CARLA.
An invalid scenario returns HTTP 422 with a list of issues. Each issue names
the problem code, the YAML location and a hint.

Start the Run
-------------

Submit the same file to ``/v1/runs``:

.. code-block:: bash

   curl -s -X POST http://127.0.0.1:8000/v1/runs \
     -F scenario=@tests/scenarios/town10_observation/observation.yaml | tee /tmp/harmony-run.json
   RUN_ID=$(python3 -c 'import json; print(json.load(open("/tmp/harmony-run.json"))["run_id"])')
   echo "$RUN_ID"

The API answers with HTTP 202, the run ID and any warnings. The run continues
in the background.

Define a helper that prints the phase, the initialization stage, the current
tick and the stop reason:

.. code-block:: bash

   harmony_status() {
     curl -s "http://127.0.0.1:8000/v1/runs/$1" | python3 -c '
   import json, sys
   s = json.load(sys.stdin)
   stage = (s.get("initialization_progress") or {}).get("stage")
   print(s["phase"], stage, s.get("current_tick"), s.get("stop_reason"))
   '
   }

Call it every few seconds:

.. code-block:: bash

   harmony_status "$RUN_ID"

The output moves through these states:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Output
     - Meaning
   * - ``preparing None`` or ``preparing resolve_runtimes``
     - The CARLA server is reserved for the run and its plan is checked.
   * - ``initializing execute_tasks``
     - The worker loads the map and spawns the actors.
   * - ``initializing confirm_initial_frame``
     - Harmony confirms the first frame of the built world.
   * - ``ready initialized``
     - The world is built. The run keeps it until you release it.

For the full status, run
``curl -s "http://127.0.0.1:8000/v1/runs/$RUN_ID" | python3 -m json.tool``.
The ``tasks`` list shows each initialization task with its phase and item
counts.

Look at the World
-----------------

Switch to the CARLA window. The map is Town10HD_Opt, cars drive along the
roads and pedestrians walk to their destinations. Move the spectator camera with the
mouse and the ``W``, ``A``, ``S`` and ``D`` keys to find them near the map
origin.

Release the Run
---------------

Release the run when you are done:

.. code-block:: bash

   curl -s -o /dev/null -w "%{http_code}\n" -X POST "http://127.0.0.1:8000/v1/runs/$RUN_ID/release"
   harmony_status "$RUN_ID"

The request returns ``202``. The phase changes to ``releasing`` and then to
``released``. Harmony destroys every actor it spawned and frees the CARLA
reservation. Another run can then use the server.

Each CARLA server serves one run at a time. A second submission while a run
holds the server returns HTTP 409.

If initialization fails, the run ends as ``failed`` after cleanup and the
``issues`` list in the status explains why. See :doc:`troubleshooting`.

Next Steps
----------

- :doc:`services-run`: two services drive a vehicle, and the run is
  recorded.
- :doc:`scenarios`: how to write your own scenario.

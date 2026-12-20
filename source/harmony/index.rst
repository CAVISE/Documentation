Harmony Overview
================

Harmony is the scenario execution core of CAVISE. You describe a driving
scenario in YAML, submit it over an HTTP API, and Harmony builds the CARLA
world, spawns the actors, advances the simulation tick by tick, exchanges
sensor data and control commands with your services, and records the run for
replay and branching.

Harmony is developed in the `CAVISE/harmony <https://github.com/CAVISE/harmony>`_
repository and runs independently of the OpenCDA workflow described in the
other sections. Both use the same CARLA 1.0 server.

Start with :doc:`installation`, then follow :doc:`first-run` and
:doc:`services-run`.

What Harmony Does
-----------------

- **Validates and compiles scenarios.** A scenario file, optional base files
  and optional run settings are merged, checked and compiled into an
  execution plan. Problems are reported with a code, a location in the YAML
  and a hint.
- **Initializes the world.** Harmony loads the map, applies physics and
  weather, configures Traffic Manager and spawns vehicles, pedestrians,
  sensors and objects in parallel batches. Each operation is journaled, so an
  interrupted run can be cleaned up safely.
- **Drives the simulation.** In ``simulate`` mode Harmony advances a
  synchronous CARLA world one fixed step at a time. At each tick it publishes
  sensor samples, waits for the commands of your services and applies them
  before the next step.
- **Hosts services.** Agent Runtimes run your perception and control services
  outside the simulator. A service reads a sensor or another service and
  publishes data or vehicle commands.
- **Records and branches runs.** The Archive Worker stores the published data
  and periodic checkpoints. You can replay a tick range or start a new run
  from a checkpoint.

Components
----------

.. list-table::
   :header-rows: 1
   :widths: 24 76

   * - Component
     - Responsibility
   * - Harmony API
     - HTTP API on port 8000. Validates and compiles scenarios, starts runs,
       reports their status and serves archives.
   * - Execution Worker
     - Executes runs: connects to CARLA, initializes the world, drives the
       simulation and releases resources afterwards.
   * - Temporal
     - Durable workflow engine. Keeps the state of every run, so a run
       survives a worker restart. Its web UI is on port 8233.
   * - Zenoh
     - Message router on port 7447. Carries sensor samples, service outputs,
       commands and checkpoints between components.
   * - Agent Runtime
     - Container that hosts your services. Each runtime has an ID that the
       deployment settings refer to.
   * - Archive Worker
     - Optional. Records runs into archives and answers replay and resume
       requests.
   * - CARLA
     - The CARLA 1.0 server. Harmony connects to it as a client.

How a Run Works
---------------

#. You send a scenario to ``POST /v1/runs``. The API merges and validates the
   files, compiles an execution plan and starts a run. The response contains
   the run ID.
#. The run goes through the ``preparing`` and ``initializing`` phases. The
   Execution Worker reserves the CARLA server, checks the assigned Agent
   Runtimes and executes the initialization tasks.
#. In ``initialize_only`` mode the run stops in the ``ready`` phase and keeps
   the world until you release it. In ``simulate`` mode the run becomes
   ``active`` and advances tick by tick until its stop condition is met.
#. Harmony then releases the resources: it destroys the spawned actors,
   restores asynchronous mode and frees the CARLA reservation. The run ends
   as ``completed``, ``released``, ``cancelled`` or ``failed``.

You follow the run by polling ``GET /v1/runs/{run_id}``.

Key Terms
---------

.. list-table::
   :header-rows: 1
   :widths: 24 76

   * - Term
     - Meaning
   * - Scenario
     - YAML document that describes the world, the entities and an optional
       completion goal. See :doc:`scenarios`.
   * - Base
     - Additional YAML file merged under the scenario. Bases let you reuse a
       common population and change only a few fields.
   * - Run settings
     - Optional ``run.yaml`` for one submission: execution mode, stop
       condition, limits, timeouts and recording. See :doc:`run-settings`.
   * - Deployment settings
     - ``harmony.yaml`` of the deployment: CARLA connections, runtime
       assignments, execution policy and archive settings. See
       :doc:`reference`.
   * - Participant
     - Logical name of a CARLA server, such as ``carla``. The scenario names a
       participant and the deployment settings map it to a host and port.
   * - Run
     - One execution of a scenario, identified by a run ID.
   * - Tick
     - One fixed simulation step. Tick 0 is the first confirmed world state.
   * - Service
     - Named application on an entity with typed input and output ports.
       See :doc:`custom-service`.
   * - Archive
     - Recorded data of one run. See :doc:`recording`.
   * - Checkpoint
     - Saved state of the world and services at one tick. A new run can start
       from it.

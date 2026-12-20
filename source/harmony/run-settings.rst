Harmony Run Settings
====================

Run settings control one submission without changing the scenario: whether
Harmony only builds the world or also simulates it, when the simulation
stops, the limits and timeouts, and what is recorded. They live in a small
YAML file, up to 8 KiB, sent as the ``run`` part of the request:

.. code-block:: bash

   curl -s -X POST http://127.0.0.1:8000/v1/runs \
     -F scenario=@my-scenario.yaml -F run=@run.yaml

The same file can be sent to ``/v1/config/validate``. Validation checks the
run settings against the scenario, for example that a goal exists when the
run stops at the goal. The settings Harmony actually applied are reported
under ``effective_settings`` in the run status.

All sections are optional:

.. code-block:: yaml

   execution: {mode: simulate}
   stop: {when: end_tick, end_tick: 600}
   limits: {max_wall_seconds: 300}
   timeouts: {carla_connect: 120s}
   recording: {enabled: true}

Execution Mode
--------------

``execution.mode`` selects what the run does after the world is built.

.. list-table::
   :header-rows: 1
   :widths: 24 76

   * - Mode
     - Behavior
   * - ``initialize_only``
     - Build the world and stay in the ``ready`` phase until the run is
       released. No simulation ticks are driven. The world must be released
       with ``POST /v1/runs/{run_id}/release``.
   * - ``simulate``
     - Build the world, then drive it tick by tick in the ``active`` phase
       until the stop condition. Requires a synchronous world and a
       synchronous Traffic Manager.

Without ``mode``, a scenario with a completion goal is simulated and a
scenario without one is only initialized.

Validation does not check the synchronous settings. A ``simulate`` run of an
asynchronous world fails in the ``preparing`` phase, before any actor is
spawned. ``world.physics.sync_mode`` and ``traffic_manager.sync_mode`` are
``true`` by default. Do not set them to ``false`` in a simulated scenario.

``execution.batch_size`` and ``execution.max_parallel_batches`` override the
deployment's initialization batching: how many items, such as actors, go into
one request to CARLA and how many requests run at the same time.

Stop Condition
--------------

``stop.when`` decides when a ``simulate`` run finishes normally.

.. list-table::
   :header-rows: 1
   :widths: 24 76

   * - Value
     - The run stops
   * - ``scenario_goal``
     - When the scenario's ``completion_goal`` is met. Requires a goal.
   * - ``end_tick``
     - After the tick given in ``stop.end_tick``.
   * - ``end_sim_time``
     - At the simulation time given in ``stop.end_sim_time_ns``, in
       nanoseconds.
   * - ``manual_release``
     - When you call ``POST /v1/runs/{run_id}/release``.

The default is ``scenario_goal`` for a simulated scenario with a goal and
``manual_release`` otherwise. ``initialize_only`` accepts only
``manual_release``. Set ``stop.end_tick`` or ``stop.end_sim_time_ns`` only
together with its ``when`` value.

The stop is reported as ``stop_reason`` in the run status: ``goal``,
``end_tick``, ``end_sim_time`` or ``stopped`` for a normal finish, and
``limit``, ``timeout``, ``failed`` or ``cancelled`` otherwise.

Limits
------

Limits are safety caps for ``simulate`` runs. They are separate from the
planned stop: a run that hits a limit ends as ``failed`` with the stop reason
``limit`` or ``timeout``.

.. list-table::
   :header-rows: 1
   :widths: 34 66

   * - Field
     - Meaning
   * - ``limits.max_ticks``
     - Maximum number of ticks. Default ``2000``, which is 100 simulated
       seconds at the default 50 ms step. An explicit ``stop.end_tick`` must
       not exceed it.
   * - ``limits.max_wall_seconds``
     - Maximum real time of the simulation in seconds. The ``active_wall``
       timeout also applies, whichever is shorter.

A long simulation therefore needs a higher ``limits.max_ticks`` and, if it
runs for more than five minutes of real time, a longer
``timeouts.active_wall``.

Timeouts
--------

Timeouts are whole seconds written with an ``s``, such as ``120s``. Omitted
values come from the deployment.

.. list-table::
   :header-rows: 1
   :widths: 24 50 26

   * - Field
     - Budget
     - Default
   * - ``carla_connect``
     - Each CARLA client operation, including connecting and loading the map.
     - 30 s
   * - ``batch``
     - One initialization task, from its first batch to its last, including
       retries.
     - ``execution_policy.timeout_ns`` of the deployment
   * - ``preparation``
     - Checking runtimes, starting the archive and confirming the first
       frame.
     - 30 s
   * - ``active_wall``
     - The ``active`` phase of a ``simulate`` run.
     - 300 s
   * - ``cleanup``
     - Releasing resources after the run.
     - 30 s

Large worlds or slow machines may need a longer ``carla_connect`` and
``batch``. The example in :doc:`services-run` uses ``120s`` and ``300s``.

Recording
---------

Recording is off by default. ``recording.enabled: true`` records the run with
the Archive Worker. See :doc:`recording` for the archive itself.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Field
     - Meaning
   * - ``profile``
     - ``standard`` (default), ``minimal``, ``full`` or ``custom``. See the
       table below.
   * - ``step``
     - Record and checkpoint every N-th tick, plus tick 0 and the final tick.
       Default ``1``.
   * - ``stop_on_write_error``
     - ``true`` (default) stops recording on the first lost write. The
       simulation continues either way and the archive ends as
       ``incomplete``.
   * - ``entities``, ``sensors``, ``services``, ``controls``
     - Rules for individual streams. See below.

Each profile sets the default for every optional stream. Checkpoints and the
run's own lifecycle records are always kept.

.. list-table::
   :header-rows: 1
   :widths: 30 14 14 14 28

   * - Stream
     - ``minimal``
     - ``standard``
     - ``full``
     - Rule key
   * - Entity poses
     - no
     - yes
     - yes
     - ``entities.default``
   * - Sensor samples
     - no
     - no
     - yes
     - ``sensors.default``
   * - Service inputs
     - no
     - no
     - yes
     - ``services.inputs``
   * - Service outputs
     - no
     - yes
     - yes
     - ``services.outputs``
   * - Service diagnostics
     - no
     - no
     - yes
     - ``services.diagnostics``
   * - Control commands
     - no
     - yes
     - yes
     - ``controls.commands``
   * - Control results
     - no
     - yes
     - yes
     - ``controls.results``

``custom`` stores nothing by default and requires at least one rule.

A rule is ``store``, ``exclude`` or ``{mode: reconstruct, adapter:
world-checkpoint}``. The reconstruct mode does not store entity poses but
rebuilds them from checkpoints during replay. Entity and sensor rules can be
narrowed by type or ID. The most specific rule wins:

.. code-block:: yaml

   recording:
     enabled: true
     profile: minimal
     step: 10
     sensors:
       by_type: {rgb_camera: exclude}
       by_entity_id: {ego: {front: store}}
     entities:
       by_type: {walker: {mode: reconstruct, adapter: world-checkpoint}}

This example records every tenth tick, stores the ``front`` camera of ``ego``
but no other camera, and rebuilds pedestrian poses from checkpoints.

Examples
--------

Simulate a scenario without a goal for 30 simulated seconds:

.. code-block:: yaml

   execution: {mode: simulate}
   stop: {when: end_sim_time, end_sim_time_ns: 30000000000}

Simulate until you release the run, for up to one hour of real time and
100000 ticks:

.. code-block:: yaml

   execution: {mode: simulate}
   stop: {when: manual_release}
   limits: {max_ticks: 100000, max_wall_seconds: 3600}
   timeouts: {active_wall: 3600s}

Only build the world of a scenario that has a goal:

.. code-block:: yaml

   execution: {mode: initialize_only}

Common Errors
-------------

Invalid run settings are rejected with HTTP 422 before anything is started.

.. list-table::
   :header-rows: 1
   :widths: 50 50

   * - Message
     - Fix
   * - ``stop.when: scenario_goal requires a scenario completion goal.``
     - Add a ``completion_goal`` or choose another stop condition.
   * - ``execution.mode: initialize_only requires manual_release.``
     - A scenario without a goal defaults to ``initialize_only``. Add
       ``execution: {mode: simulate}`` to use ``end_tick`` or
       ``end_sim_time``.
   * - ``limits require execution.mode: simulate.``
     - Remove the limits or simulate the run.
   * - ``timeouts.batch: Input should be a valid string``
     - Write timeouts with a unit, such as ``90s``.
   * - ``recording.profile: custom requires at least one stream rule.``
     - Add a rule or use another profile.

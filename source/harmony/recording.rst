Recording, Replay and Resume
============================

Harmony can record a simulated run into an archive, return any part of it
later, and start a new run from a saved checkpoint. This page uses the run
from :doc:`services-run`. Keep its ``RUN_ID``, or list the archives to find
it.

Before You Start
----------------

Recording needs two things:

- the Archive Worker, started with the ``archive`` Compose profile as shown in
  :doc:`installation`;
- ``recording.enabled: true`` in the run settings. :doc:`run-settings`
  describes the profiles and stream rules.

While the run is active, ``archive_status`` in its status is ``recording``.
After cleanup it is ``complete`` if every required record and the final
inventory were written, and ``incomplete`` otherwise. An incomplete archive
can still be listed and read.

What Is Recorded
----------------

An archive contains the messages published during the run, in their original
binary form, ordered by tick:

- the run manifest and lifecycle events;
- entity poses, sensor samples, service inputs and outputs, control commands
  and their results, as selected by the recording profile;
- checkpoints: the state of the CARLA world, the scheduler and the services
  at tick 0, at every ``recording.step`` ticks and at the final tick.

Archives are stored in the ``harmony-archives`` Docker volume and survive a
restart of Harmony.

List Archives
-------------

Run in **Linux Bash or Ubuntu in WSL2**:

.. code-block:: bash

   curl -s "http://127.0.0.1:8000/v1/archives?offset=0&limit=50" | python3 -m json.tool

Each entry has the ``run_id``, the ``status`` (``complete`` or
``incomplete``) and the archive ``schema_version``. ``limit`` is between 1
and 100.

List Checkpoints
----------------

.. code-block:: bash

   curl -s "http://127.0.0.1:8000/v1/archives/$RUN_ID/checkpoints" | python3 -c '
   import json, sys
   page = json.load(sys.stdin)
   print("archive:", page["archive"]["status"])
   for c in page["checkpoints"]:
       print(c["checkpoint_id"], c["tick_id"], c["sim_time_ns"])
   '

A checkpoint ID has the form ``tick-N``. ``sim_time_ns`` is the simulation
time of that tick. The list is paged with ``offset`` and ``limit`` like the
archive list.

Replay a Tick Range
-------------------

``replay`` returns the recorded messages of an inclusive tick range of at most
1000 ticks. It reads only the archive and does not need CARLA:

.. code-block:: bash

   curl -s "http://127.0.0.1:8000/v1/archives/$RUN_ID/replay?first_tick=0&last_tick=20" \
     -o /tmp/replay.json
   python3 -c '
   import json
   data = json.load(open("/tmp/replay.json"))
   print(len(data["original"]), "records")
   for record in data["original"]:
       if "pose" in record:
           print(record["tick"], record["key"], record["pose"]["position"])
   ' | head -20

The response has three parts:

.. list-table::
   :header-rows: 1
   :widths: 22 78

   * - Field
     - Content
   * - ``original``
     - The recorded messages. Each has its Zenoh ``key``, ``tick``,
       ``sim_time_ns``, producer ``epoch``, sequence number ``seq`` and the
       message bytes in ``data_b64``. Entity pose messages also carry the
       decoded ``pose``.
   * - ``reconstructed``
     - Entity poses rebuilt from checkpoints for entities recorded with the
       ``reconstruct`` rule.
   * - ``observation``
     - With ``include_observation=true`` and a single tick
       (``first_tick`` equal to ``last_tick``), the tick boundary and world
       snapshot messages of that tick.

The messages are those of the Harmony wire format. The ``harmony_contracts``
package in the Harmony repository decodes them.

A range that would produce too much data returns HTTP 413. Request a shorter
range.

Resume from a Checkpoint
------------------------

Resuming starts a **new run** from a checkpoint of an archived run. Harmony
restores the CARLA world, the services and the scheduler to the checkpoint
and continues from its tick. The original archive is not changed.

Make sure CARLA is free and the Agent Runtime from :doc:`services-run` is
running. Send the same scenario files as the original run and select a
checkpoint with exactly one of ``checkpoint_id``, ``tick`` or
``at_or_before_time_ns``. Without a selector, Harmony uses the latest
checkpoint.

From the **Harmony repository root**:

.. code-block:: bash

   S=tests/scenarios/town10_observation
   curl -s -X POST "http://127.0.0.1:8000/v1/archives/$RUN_ID/resume?tick=10" \
     -F scenario=@$S/recorded_goal.yaml -F base=@$S/observation.yaml -F run=@$S/run.yaml \
     | tee /tmp/harmony-branch.json
   BRANCH_ID=$(python3 -c 'import json; print(json.load(open("/tmp/harmony-branch.json"))["run_id"])')
   harmony_status "$BRANCH_ID"

The request returns HTTP 202 with the new run ID. While the new run prepares,
the stage shows ``read_checkpoint`` and ``validate_checkpoint``, then the
runtime checks, ``start_archive`` and ``restore_checkpoint``. The run then becomes ``active``
at the checkpoint's tick and continues until its stop condition, here the
goal. The ``origin`` field of its status names the parent run and the
checkpoint.

The scenario must compile to the same plan as the original run. A changed
entity, sensor or service is rejected before the world is touched. The run
settings may differ: you can, for example, stop the branch at another tick or
record it with another profile. With ``execution.mode: initialize_only`` the
new run stops in ``ready`` at the restored state until you release it.

Services that keep state between ticks must support checkpoints. See
:ref:`harmony-stateful-services`.

Errors
------

.. list-table::
   :header-rows: 1
   :widths: 18 82

   * - Status
     - Meaning
   * - 404
     - No archive exists for this run ID.
   * - 409
     - The archive is corrupt, or CARLA is reserved by another run.
   * - 413
     - The replay range produces too much data.
   * - 422
     - Invalid scenario files or query parameters, for example a replay
       window of more than 1000 ticks, or two checkpoint selectors at once.
   * - 503
     - The Archive Worker is not running or not configured.

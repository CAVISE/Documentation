Writing Harmony Scenarios
=========================

A Harmony scenario is a YAML document that describes the initial world, the
entities in it and, optionally, when the scenario is complete. This page
explains the document section by section, then shows how to combine files and
how to read validation results.

Start from a working file. ``tests/scenarios/town10_observation`` in the
Harmony repository contains the scenarios used in :doc:`first-run` and
:doc:`services-run`.

A Complete Example
------------------

The following scenario loads Town10HD_Opt in synchronous mode, places one
connected vehicle driven by CARLA autopilot and one pedestrian, and completes
when the vehicle is 20 m down the road:

.. code-block:: yaml

   scenario_info:
     schema_version: "1.0"
     scenario_name: Autopilot along Town10 road
     description: One autopilot vehicle and one pedestrian.

   world:
     participant_id: carla
     map_source: {map_source_type: installed_town, town: Town10HD_Opt}
     physics: {sync_mode: true, fixed_delta_ns: 50000000}
     weather: {sun_altitude_angle: 45, cloudiness: 10}

   traffic_manager: {sync_mode: true, global_speed_perc: 0}

   objects:
     entities:
       - entity_type: cav
         entity_id: ego
         blueprint: vehicle.tesla.model3
         autopilot_enabled: true
         pose: {position: {x: 30, y: 137.52, z: 0.5}, rotation: {roll: 0, pitch: 0, yaw: 0.34}}
       - entity_type: walker
         entity_id: ped-01
         blueprint: "walker.pedestrian.*"
         pose: {position: {x: -31, y: -50, z: 1.2}, rotation: {roll: 0, pitch: 0, yaw: 0}}
         destination: {x: -8, y: -50, z: 0.15}

   completion_goal:
     type: vehicle_reaches_point
     entity: ego
     point: {x: 50, y: 137.6}
     radius_m: 2

Positions are CARLA world coordinates in metres, rotations are in degrees.
Take positions from the map, for example from
``world.get_map().get_spawn_points()`` in a CARLA client, or from the
spectator location in the CARLA window. A spawn fails when the pose collides
with a building, an object or another actor. A vehicle placed off the road
spawns, but Traffic Manager cannot drive it.

Top-Level Sections
------------------

.. list-table::
   :header-rows: 1
   :widths: 26 12 62

   * - Section
     - Required
     - Content
   * - ``scenario_info``
     - Yes
     - ``schema_version: "1.0"``, plus optional ``scenario_id``,
       ``scenario_name`` and ``description``. Harmony fills in the source
       file names.
   * - ``world``
     - Yes
     - CARLA participant, map, physics, seed and weather.
   * - ``objects``
     - No
     - ``entities``: every vehicle, pedestrian, roadside unit and object.
   * - ``sensor_definitions``
     - No
     - Reusable sensor models, referenced by sensor mounts.
   * - ``traffic_manager``
     - No
     - CARLA Traffic Manager settings and generated background traffic.
   * - ``completion_goal``
     - No
     - Condition that completes the scenario in ``simulate`` mode.
   * - ``blueprint_selection``
     - No
     - Weighted selection of vehicle classes for generated traffic.
   * - ``coperception``
     - No
     - Cooperative-perception settings.

Unknown keys are rejected with ``UNKNOWN_FIELD``, so a typo does not go
unnoticed.

World
-----

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Field
     - Meaning
   * - ``participant_id``
     - Name of the CARLA connection in the deployment settings, usually
       ``carla``.
   * - ``map_source``
     - ``{map_source_type: installed_town, town: Town10HD_Opt}`` for a map
       installed in the server, or ``{map_source_type: opendrive, resource:
       ...}`` for an OpenDRIVE road network that CARLA generates.
   * - ``physics.sync_mode``
     - ``true`` (default): CARLA advances only when Harmony ticks it. Required
       for ``simulate`` mode. ``false``: CARLA runs freely.
   * - ``physics.fixed_delta_ns``
     - Simulation time of one tick in nanoseconds. Default ``50000000``
       (50 ms, 20 ticks per simulated second).
   * - ``physics.substepping``, ``max_substep_delta_ns``, ``max_substeps``
     - Physics substeps within a tick. With substepping on,
       ``fixed_delta_ns`` must not exceed
       ``max_substep_delta_ns * max_substeps``.
   * - ``seed``
     - Random seed for world initialization. Default ``11``.
   * - ``weather``
     - ``sun_altitude_angle``, ``cloudiness``, ``precipitation``,
       ``precipitation_deposits``, ``wind_intensity``, ``fog_density``,
       ``fog_distance``, ``fog_falloff`` and ``wetness``. Percentages are
       between 0 and 100.

Entities
--------

Each entry in ``objects.entities`` has an ``entity_type`` and an
``entity_id``. IDs must be unique: goals, services, recording rules and
replays refer to entities by ID. Spawned entities also need a ``blueprint``
and a ``pose``. A blueprint can be an exact ID such as
``vehicle.tesla.model3`` or a filter such as ``"walker.pedestrian.*"``.

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - ``entity_type``
     - Use and specific fields
   * - ``cav``
     - Connected and automated vehicle. Can carry ``sensors``,
       ``applications`` and ``goals``. ``autopilot_enabled`` hands it to
       Traffic Manager. Leave it ``false`` when a service drives the vehicle.
   * - ``rsu``
     - Roadside unit. Can carry ``sensors`` and ``applications``.
   * - ``background_vehicle``
     - Vehicle driven by Traffic Manager. Optional ``vehicle_speed_perc``
       and ``auto_lane_change`` override the global Traffic Manager settings
       for this vehicle.
   * - ``walker``
     - Pedestrian. With ``destination``, CARLA's walker AI walks it there at
       ``speed_mps`` (default 1.4). Without it, the pedestrian stands still.
   * - ``static_simulation_object``
     - Stationary prop. ``attributes`` sets blueprint attributes.
       ``simulate_physics`` is ``false`` by default.
   * - ``custom_simulation_object``
     - Any other CARLA actor. ``parent_entity_id`` attaches it to another
       entity. ``simulate_physics`` is ``true`` by default.
   * - ``map_entity``
     - Object that already exists in the map, referenced by
       ``map_object_id`` and ``reference_type`` (``landmark`` or
       ``environment_object``). Nothing is spawned.

All spawned entities accept an optional ``name`` and an RGB ``color``.

Traffic Manager
---------------

``traffic_manager`` configures CARLA Traffic Manager for all background
vehicles and autopilot vehicles. Use ``sync_mode: true`` together with a
synchronous world.

.. list-table::
   :header-rows: 1
   :widths: 36 64

   * - Field
     - Meaning
   * - ``global_speed_perc``
     - Percentage difference from the speed limit. ``0`` drives at the limit,
       ``30`` drives 30 % slower, negative values drive faster. Default
       ``-100``.
   * - ``global_distance``
     - Distance to keep to the vehicle ahead, in metres. Default ``5``.
   * - ``auto_lane_change``
     - Allow automatic lane changes. Default ``false``.
   * - ``ignore_lights_percentage``, ``ignore_signs_percentage``,
       ``ignore_vehicles_percentage``, ``ignore_walkers_percentage``
     - Probability, in percent, of ignoring traffic lights, signs, vehicles
       or pedestrians.
   * - ``seed``
     - Traffic Manager random seed.
   * - ``spawn_ranges``
     - Generate additional background vehicles on a grid. Each range sets
       ``x_min``, ``x_max``, ``y_min``, ``y_max``, ``x_step``, ``y_step``,
       ``vehicle_num`` and an ``entity_id_prefix`` for the generated IDs.
   * - ``blueprint``
     - Exact vehicle blueprint for generated traffic. Without it, a random
       ``vehicle.*`` blueprint is chosen. Not used when
       ``blueprint_selection.use_multi_class_bp`` is enabled.

Sensors
-------

Sensors are declared in two places. ``sensor_definitions`` defines a sensor
model once. A ``sensors`` entry on a ``cav`` or ``rsu`` mounts an instance of
it:

.. code-block:: yaml

   sensor_definitions:
     front_camera:
       sensor_type: rgb_camera
       blueprint: sensor.camera.rgb
       attributes: {image_size_x: 800, image_size_y: 600, fov: 90}
       sensor_tick_ns: 100000000

   objects:
     entities:
       - entity_type: cav
         entity_id: ego
         blueprint: vehicle.tesla.model3
         pose: {position: {x: 30, y: 137.52, z: 0.5}, rotation: {roll: 0, pitch: 0, yaw: 0.34}}
         sensors:
           - sensor_id: front
             definition_id: front_camera
             pose: {position: {x: 1.5, y: 0, z: 1.6}, rotation: {roll: 0, pitch: 0, yaw: 0}}

The mount pose is relative to the entity. ``sensor_id`` must be unique on that
entity. ``attachment_type`` is ``rigid`` by default. ``sensor_tick_ns`` is the
sampling interval in simulation time. ``0`` samples at every tick.

.. list-table::
   :header-rows: 1
   :widths: 22 34 44

   * - ``sensor_type``
     - ``blueprint``
     - Payload schema of its samples
   * - ``imu``
     - ``sensor.other.imu``
     - ``harmony/imu/flu/v1``
   * - ``gnss``
     - ``sensor.other.gnss``
     - ``harmony/gnss-wgs84/v1``
   * - ``rgb_camera``
     - ``sensor.camera.rgb``
     - ``harmony/camera-rgb8/v1``
   * - ``lidar``
     - ``sensor.lidar.ray_cast``
     - ``harmony/lidar-xyzi-flu/v1``
   * - ``semantic_lidar``
     - ``sensor.lidar.ray_cast_semantic``
     - ``harmony/lidar-semantic-flu/v1``
   * - ``collision``
     - ``sensor.other.collision``
     - ``harmony/collision-impulse/v1``

Harmony converts IMU, LiDAR and collision samples to a vehicle frame with X
forward, Y left and Z up (FLU). Camera images are RGB with 8 bits per channel.
Collision sensors report events and have no sampling interval.

Services
--------

A service is an application with an ``instance_id`` and typed ports. It runs
in an Agent Runtime, receives data at each tick and can publish data or
control the vehicle:

.. code-block:: yaml

   applications:
     - application_type: imu_observer
       instance_id: observer
       inputs:
         - {name: sample, schema_id: harmony/imu/flu/v1, source: {sensor_id: imu}}
       outputs:
         - {name: acceleration, schema_id: harmony/forward-acceleration-mps2/v1}
     - application_type: straight_pilot
       instance_id: pilot
       inputs:
         - name: acceleration
           schema_id: harmony/forward-acceleration-mps2/v1
           source: {instance_id: observer, port: acceleration}
       outputs:
         - {name: command, schema_id: harmony/vehicle-control/v1, vehicle_control: true}

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Field
     - Meaning
   * - ``application_type``
     - Service type registered in the Agent Runtime.
   * - ``instance_id``
     - Unique service ID. The deployment settings assign it to a runtime.
   * - ``inputs``
     - Each input has a ``name``, a ``schema_id`` and a ``source``:
       ``{sensor_id: ...}`` for a sensor mounted on the same entity, or
       ``{instance_id: ..., port: ...}`` for the output of another service.
   * - ``outputs``
     - Each output has a ``name`` and a ``schema_id``.
       ``vehicle_control: true`` sends the output to the entity as a control
       command and requires the schema ``harmony/vehicle-control/v1``.

The services form a graph. Harmony orders it and rejects unknown sources,
mismatched schemas, cycles and inputs that read a ``vehicle_control``
output. The current runtime protocol has two limits:
a service has exactly one input, and named services cannot have
``settings``. Applications without ``instance_id`` are legacy applications
without ports and do not run in an Agent Runtime.

To run, every service must be assigned to a runtime in the deployment
settings. See :ref:`harmony-runtime-assignments`.

Completion Goal
---------------

``completion_goal`` ends a ``simulate`` run when a vehicle reaches a point in
the horizontal plane:

.. code-block:: yaml

   completion_goal:
     type: vehicle_reaches_point
     entity: ego
     point: {x: 50, y: 137.6}
     radius_m: 2

``entity`` must be a ``cav`` or ``background_vehicle``. Harmony checks the
goal at every confirmed tick. A scenario with a goal runs in ``simulate``
mode and stops at the goal unless the run settings say otherwise. See
:doc:`run-settings`.

.. _harmony-merge:

Combining Files
---------------

A submission can contain one scenario file and any number of base files. The
bases are merged in the order given, then the scenario is merged over them.
Later files win.

.. code-block:: bash

   curl -s -X POST http://127.0.0.1:8000/v1/config/validate \
     -F scenario=@night.yaml -F base=@town10-population.yaml

- Mappings are merged key by key. A scenario that sets only
  ``world.weather`` keeps the rest of ``world`` from the base.
- **Lists are replaced as a whole.** To change one entity, repeat the
  complete ``objects.entities`` list in the scenario.
- OmegaConf interpolation such as ``${world.seed}`` is resolved after
  merging. A broken reference is reported as ``INTERPOLATION_ERROR``.

``recorded_goal.yaml`` in the example directory is an overlay of this kind for
``observation.yaml``.

Validation Results
------------------

``POST /v1/config/validate`` and ``POST /v1/runs`` check the same things. A
rejected scenario returns HTTP 422 with an ordered list of issues:

.. code-block:: json

   {"detail": [{"severity": "error", "code": "UNKNOWN_REFERENCE",
                "source_name": "composed_scenario",
                "location": "$.completion_goal.entity",
                "message": "Unknown entity 'nobody'.",
                "hint": "Reference a cav or background_vehicle declared in objects.entities."}]}

``location`` is a path in the merged document. ``source_name`` names the file,
or ``composed_scenario`` for the merged result. Issues with the severity
``warning`` do not block a run and are returned with a successful response.

.. list-table::
   :header-rows: 1
   :widths: 36 64

   * - Code
     - Typical cause
   * - ``YAML_SYNTAX_ERROR``
     - The file is not valid YAML.
   * - ``MISSING_FIELD``, ``UNKNOWN_FIELD``, ``INVALID_TYPE``
     - A required key is missing, a key is misspelled, or a value has the
       wrong type.
   * - ``OUT_OF_RANGE``
     - A value is outside its range, such as a weather percentage above 100.
   * - ``DUPLICATE_ID``, ``UNKNOWN_REFERENCE``
     - An ID repeats, or a goal, sensor or service refers to an ID that does
       not exist.
   * - ``INCONSISTENT_CONFIGURATION``
     - Fields contradict each other, such as substeps that cannot cover a
       tick.
   * - ``UNSUPPORTED_SCHEMA_VERSION``, ``UNSUPPORTED_FEATURE``
     - The document uses a schema version or feature that Harmony does not
       support.
   * - ``SCENARIO_NOT_FOUND``, ``SCENARIO_CATALOG_UNAVAILABLE``
     - A stored scenario does not exist, or the catalog is not configured.

Saving Scenarios in the Catalog
-------------------------------

Harmony can store validated scenarios as numbered revisions. The catalog is
disabled unless the API has a database. Set ``HARMONY_DATABASE_URL`` for the
``harmony-api`` service, for example to an SQLite file on a mounted volume or
to a PostgreSQL URL.

Add ``save_as`` to a run submission to store the scenario, together with its
base files, as a new revision under that name:

.. code-block:: bash

   curl -s -X POST http://127.0.0.1:8000/v1/runs \
     -F scenario=@tests/scenarios/town10_observation/observation.yaml \
     -F save_as=town10-observation

Later, validate or start the stored scenario by name with a JSON body. Omit
``revision_number`` to use the latest revision:

.. code-block:: bash

   curl -s -X POST http://127.0.0.1:8000/v1/runs \
     -H 'Content-Type: application/json' \
     -d '{"source_type": "stored", "catalog_name": "town10-observation", "revision_number": 1}'

A JSON submission cannot add bases or run settings. The stored revision
already contains its bases.

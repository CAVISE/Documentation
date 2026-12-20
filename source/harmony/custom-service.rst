Writing a Service
=================

A service is your code that takes part in a simulation: it reads sensor data
or the output of another service at each tick and publishes data or vehicle
commands. Services run in an Agent Runtime, a separate container connected to
Harmony through Zenoh. This page builds a small control service, tests it
without a simulator, packages it into a runtime image and uses it in a
scenario.

Complete :doc:`services-run` first. It starts the reference runtime that this
page extends.

How a Service Is Called
-----------------------

For each tick, Harmony publishes the sensor samples due at that tick. The
runtime passes each service the data of its input and calls ``process``.
The service returns its outputs. Harmony waits until every service due at
the tick has finished, applies the vehicle commands, and only then advances
CARLA by one step. A command computed from tick N therefore acts on the step from N to
N + 1, and within the run's timeouts the result does not depend on how long
``process`` takes.

A service is a Python class with three methods:

.. list-table::
   :header-rows: 1
   :widths: 26 74

   * - Method
     - Purpose
   * - ``start()``
     - Called once before the first tick. Open files, load models or connect
       to devices here.
   * - ``process(inputs, stamps)``
     - Called with the received data by input name. Returns outputs by output
       name. Each output must use the stamp given in ``stamps`` for its name.
       Leave an output out of the result to publish nothing on it.
   * - ``close()``
     - Called once at the end, also after a failed start. Release resources
       here.

The runtime creates services through a *factory*: a callable that receives
the service declaration (``ServiceSpec``) and returns an unstarted service. A
class whose constructor takes the declaration is a factory. ``ServiceSpec``
contains the run, entity and instance IDs, the application type and the
declared input and output ports.

An output is either ``PortData`` (a stamp, a schema ID and the payload bytes)
or ``VehicleCommand`` (a stamp, ``throttle`` and ``brake`` between 0 and 1,
and ``steer`` between -1 and 1, positive to the right).

If ``process`` raises an exception, the runtime reports the service as
failed and the run fails.

Write the Service
-----------------

The example service ``imu_cruise`` reads the vehicle's IMU and drives forward:
it sets the throttle to 0.4 while the forward acceleration is below
0.5 m/s² and coasts above it. Create a directory for your runtime next to the
Harmony repository:

.. code-block:: text

   my-runtime/
   ├── Dockerfile
   ├── my_services/
   │   ├── __init__.py
   │   ├── __main__.py
   │   └── cruise.py
   └── tests/
       └── test_cruise.py

``my_services/__init__.py`` can be empty. ``my_services/cruise.py``:

.. code-block:: python

   """Drive forward with a fixed throttle until the vehicle accelerates."""

   from collections.abc import Mapping

   from agent_runtime import Output, ServiceSpec
   from harmony_contracts.imu import SCHEMA_ID as IMU_SCHEMA
   from harmony_contracts.imu import ImuReading
   from harmony_contracts.messages import PortData, Stamp, VehicleCommand


   class ImuCruise:
       """Throttle 0.4 below 0.5 m/s² of forward acceleration, coast above it."""

       # The service keeps no state between ticks, so checkpoints need no hooks.
       checkpoint_version = None

       def __init__(self, spec: ServiceSpec) -> None:
           if len(spec.inputs) != 1 or spec.inputs[0].schema_id != IMU_SCHEMA:
               raise ValueError("imu_cruise needs one IMU input")
           if len(spec.outputs) != 1 or not spec.outputs[0].vehicle_control:
               raise ValueError("imu_cruise needs one vehicle control output")
           self.input = spec.inputs[0].name
           self.output = spec.outputs[0].name

       def start(self) -> None:
           """Acquire resources. This service needs none."""

       def process(
           self, inputs: Mapping[str, PortData], stamps: Mapping[str, Stamp]
       ) -> Mapping[str, Output]:
           """Turn one IMU sample into one vehicle command."""
           reading = ImuReading.from_port(inputs[self.input])
           throttle = 0.4 if reading.acceleration_mps2.x < 0.5 else 0.0
           return {self.output: VehicleCommand(stamps[self.output], throttle, 0.0, 0.0)}

       def close(self) -> None:
           """Release resources. This service holds none."""

The constructor checks the declared ports, so a scenario that wires the
service wrongly fails when the run starts instead of at the first tick.
``ImuReading`` decodes the ``harmony/imu/flu/v1`` payload. Other sensor
payloads have decoders in ``harmony_contracts.sensor_payloads``.

``checkpoint_version = None`` declares the service stateless. Always set
this attribute. See :ref:`harmony-stateful-services` for services with state.

Test It Without a Simulator
---------------------------

``AgentHost`` is the part of the runtime that calls a service. A test can
drive it with hand-made samples. ``tests/test_cruise.py``:

.. code-block:: python

   from agent_runtime import AgentHost, ServiceSpec
   from harmony_contracts.imu import SCHEMA_ID, ImuReading, Vector3
   from harmony_contracts.messages import Stamp, VehicleCommand
   from harmony_contracts.ports import COMMAND_SCHEMA_ID, InputPort, OutputPort, SensorSource
   from harmony_contracts.streams import EventIdentity
   from my_services.cruise import ImuCruise

   SPEC = ServiceSpec(
       "run", "ego", "cruise", "imu_cruise", "epoch",
       (InputPort("imu", SCHEMA_ID, SensorSource("imu")),),
       (OutputPort("command", COMMAND_SCHEMA_ID, vehicle_control=True),),
   )


   def test_cruise_throttles_until_the_vehicle_accelerates():
       host = AgentHost(SPEC, {"imu_cruise": ImuCruise})
       stream = SPEC.inputs[0].stream("run", "ego")
       try:
           for tick, (acceleration, throttle) in enumerate([(0.1, 0.4), (0.9, 0.0)]):
               time_ns = tick * 50_000_000
               sample = ImuReading(Vector3(acceleration, 0, 0), Vector3(0, 0, 0)).to_port(
                   Stamp(EventIdentity(stream, "sensor", tick), tick, time_ns)
               )
               (command,), _ = host.execute({"imu": sample}, tick, time_ns)
               assert command == VehicleCommand(command.stamp, throttle, 0.0, 0.0)
       finally:
           host.close()

Run it with the Harmony environment, from the **Harmony repository root**.
The project uses `uv <https://docs.astral.sh/uv/>`_:

.. code-block:: bash

   uv sync
   PYTHONPATH=../my-runtime uv run python -m pytest ../my-runtime/tests

Register the Service
--------------------

The runtime looks services up by their exact ``application_type``. The
standard entry point registers only the reference services, so your runtime
needs its own. ``my_services/__main__.py``:

.. code-block:: python

   """Run an Agent Runtime with the reference services and ImuCruise."""

   import json
   import os
   import signal
   from contextlib import closing
   from threading import Event

   import zenoh

   from agent_runtime import reference_factories
   from agent_runtime.daemon import RuntimeHost
   from my_services.cruise import ImuCruise


   def main() -> None:
       factories = {**reference_factories(), "imu_cruise": ImuCruise}
       config = zenoh.Config()
       config.insert_json5("mode", '"client"')
       config.insert_json5("connect/endpoints", json.dumps([os.environ["HARMONY_ZENOH_ENDPOINT"]]))
       config.insert_json5("scouting/multicast/enabled", "false")

       stop = Event()
       signal.signal(signal.SIGTERM, lambda *_: stop.set())
       signal.signal(signal.SIGINT, lambda *_: stop.set())

       runtime_id = os.environ["HARMONY_RUNTIME_ID"]
       with (
           zenoh.open(config) as session,
           closing(RuntimeHost(session, runtime_id, factories)) as host,
       ):
           while not stop.is_set():
               host.dispatch()


   if __name__ == "__main__":
       main()

It is the standard entry point with one more factory. ``RuntimeHost`` answers
Harmony's availability checks with the registered types, so a scenario that
uses an unknown type fails before CARLA is touched.

Build the Runtime Image
-----------------------

Extend the reference runtime image. ``my-runtime/Dockerfile``:

.. code-block:: dockerfile

   FROM harmony-runtime:local
   COPY my_services ./my_services
   ENTRYPOINT ["python", "-m", "my_services"]

Build ``harmony-runtime:local`` as in :doc:`services-run`, then build your
image from the directory that contains ``my-runtime``:

.. code-block:: bash

   docker build -t my-runtime:local my-runtime

The base image contains Python 3.12, Zenoh, pydantic, ``harmony_contracts``
and ``agent_runtime`` in the virtual environment ``/app/.venv``. It runs as an
unprivileged user. To add a dependency of your services, install it into that
environment as ``root`` before the ``ENTRYPOINT`` line:

.. code-block:: dockerfile

   USER root
   RUN /usr/local/bin/python3 -m pip install --no-cache-dir \
         --target /app/.venv/lib/python3.12/site-packages numpy
   USER 65532:65532

Use the Service
---------------

Declare the service on a vehicle that carries an IMU, and let it drive:

.. code-block:: yaml

   sensor_definitions:
     imu: {sensor_type: imu, blueprint: sensor.other.imu}

   objects:
     entities:
       - entity_type: cav
         entity_id: ego
         blueprint: vehicle.tesla.model3
         autopilot_enabled: false
         pose: {position: {x: 30, y: 137.52, z: 0.5}, rotation: {roll: 0, pitch: 0, yaw: 0.34}}
         sensors:
           - sensor_id: imu
             definition_id: imu
             pose: {position: {x: 0, y: 0, z: 0}, rotation: {roll: 0, pitch: 0, yaw: 0}}
         applications:
           - application_type: imu_cruise
             instance_id: cruise
             inputs: [{name: imu, schema_id: harmony/imu/flu/v1, source: {sensor_id: imu}}]
             outputs: [{name: command, schema_id: harmony/vehicle-control/v1, vehicle_control: true}]

.. _harmony-runtime-assignments:

Assign Services to Runtimes
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Assign the service to a runtime in the deployment settings used by the API:

.. code-block:: yaml

   environment:
     runtime_instances: [edge]
     runtime_assignments:
       - {service_instance_id: cruise, runtime_instance_id: edge}

``runtime_instances`` lists the runtime IDs of the deployment.
``runtime_assignments`` maps every service ``instance_id`` to one of them.
Several services can share a runtime, and services of one scenario can be
spread over several runtimes. Restart the API after changing the settings.

Start the Runtime
~~~~~~~~~~~~~~~~~

Start your image in place of the reference runtime, from the **Harmony
repository root**:

.. code-block:: bash

   export RUNTIME_IMAGE=my-runtime:local RUNTIME_NETWORK=harmony_default \
     HARMONY_ZENOH_ENDPOINT=tcp/zenoh:7447 HARMONY_RUNTIME_ID=edge
   docker compose -p harmony-edge -f deploy/runtime/compose.yaml up -d

Then submit the scenario as in :doc:`services-run`. ``check_runtimes``
confirms that ``edge`` can host ``cruise`` before the world is built.

Current Limits
--------------

- A service has exactly one input. Services that need several sources are
  not supported yet.
- Services with an ``instance_id`` cannot receive ``settings`` from the
  scenario. Use separate application types or configure the image.
- A service cannot read another service's ``vehicle_control`` output.

.. _harmony-stateful-services:

Services with State
-------------------

A service that keeps state between ticks, such as a filter or a counter, must
save and restore that state for checkpoints, or a resumed run would start it
from scratch. Set ``checkpoint_version`` to a positive integer and implement
two methods:

.. code-block:: python

   import json

   from harmony_contracts.checkpoints import CheckpointSource, ComponentState


   class TickCounter:
       checkpoint_version = 1

       def __init__(self, spec):
           self.component_id = f"service:{spec.instance_id}"
           self.count = 0

       def save_state(self, source: CheckpointSource) -> ComponentState:
           payload = json.dumps({"count": self.count}).encode()
           return ComponentState.from_payload(
               source, self.component_id, self.checkpoint_version, payload
           )

       def restore_state(self, state: ComponentState) -> None:
           self.count = json.loads(state.payload)["count"]

       # start, process and close as in ImuCruise

The component ID is ``service:`` followed by the instance ID, and the state
version is ``checkpoint_version``. The payload must be JSON. Increase
``checkpoint_version`` when the state format changes: Harmony refuses to
restore a checkpoint saved with another version.

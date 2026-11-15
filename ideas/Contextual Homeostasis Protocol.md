# The Contextual Homeostasis Protocol (CHP)

Modern APIs often force a trade-off between static REST schemas and more complex RPC layers. The Contextual Homeostasis Protocol (CHP) explores a different pattern: dynamic state machines communicated through structured updates that can be interpreted by autonomous AI agents and runtime-rendered interfaces. CHP is a continuous dialogue in which either peer can publish context and an action horizon, and the other may invoke an offered action. Either peer can then publish further updates, while each manages its own context.

## Protocol Semantics and Reference Notation

CHP defines the meaning of peer updates. TOML is the principal reference representation used in this article's examples; other encodings may represent the same CHP concepts differently. The protocol relies on the following concepts:

### State, Tables, and Sequences
Each peer's state is a collection of named entries, including root-level entries, whose values may be scalars, tables, or sequences. CHP defines how updates are sent to the peer and how they should be interpreted. In the TOML implementation of CHP, a field or a whole entry can be updated by direct assignment or by partial update. An extension operation is also defined to append new elements to a sequence.

Example:

```toml
[device.motor]
rpm = 0
```

This event signals an update to the `device.motor` table, specifically setting the `rpm` field to `0`, without affecting any other fields that may exist in the table.

It is equivalent to:

```toml
device.motor.rpm = 0
```

By contrast, `device.motor = { rpm = 0 }` replaces the whole `device.motor` table, including any other fields it previously contained.

Sequences are ordered values. CHP updates can replace a sequence in full or extend it by appending an event; they cannot address an element by index. In the TOML representation, `a = [1, 2, 3]` assigns the whole sequence, while an array-of-tables entry appends an object:

```toml
[[messages]]
text = "hello"
```

Each such entry appends one object, without merging it into earlier entries. This extension form cannot append scalar values. An empty entry (`[[messages]]` with no fields) appends an empty object. An empty assignment such as `messages = []` signals an empty sequence; the receiver may keep it empty, delete it, or ignore the signal.

TOML does not allow assignment and extension of the same path in one document. A TOML representation that needs both operations must put them in separate documents and transmit them sequentially; this is a TOML constraint, not a CHP rule about messages.

CHP defines appending scalar values too, although the TOML reference representation only supports appending objects via array-of-tables entries. The following illustrative syntax would require an extension to TOML; neither example is standard TOML.

```toml
# Example of scalar sequence extension (not standard TOML)
[[numbers]]
42
```

```toml
[[messages]]
"""
This is an example of a multi-line string in a scalar message.
"""
```

**Empty containers are up to the receiver.** CHP has no delete operation. An encoding that represents empty tables or sequences can use an empty container to signal that the container is now empty. The receiving peer decides what that means for its context: it may delete the entry, keep an empty table or sequence, or ignore the signal; it may also decide differently for different paths. A peer that needs a particular reading must document it, for example through a schema description. In TOML, which has no null, an empty table can indicate that a field is gone or that it is an empty table; the receiver decides which meaning applies.

**Incoherent updates are up to the receiver.** CHP does not guarantee that a peer's messages are consistent with each other or with the schemas it published: an update may treat a sequence as a table or vice versa, or carry values its schema does not describe, and a new schema may not match the data already sent. The receiving peer decides how to react. A reasonable default is to trust the publishing peer: an update that changes a value's shape rewrites that value, and data and schema that disagree are both kept. A receiver may instead reject or ignore such an update, or keep only the part of the data that its schema describes.

**Published values can always change.** State is last-write-wins: a peer may change any value it published, at any time, and nothing records what it was before. A receiver that relies on a value staying fixed, such as a commitment or a move already played, must not trust the peer's current state for it: it keeps its own copy of what it relied on, or treats the path as final and refuses any later change. A protocol built on CHP that needs fixed values documents which paths are final, so that an honest sender never changes them.

### Schemas

Schema keywords use the vocabulary of JSON Schema, a standard for describing JSON structures; CHP uses a constrained subset of its keywords, including `type`, `properties`, `required`, `description`, and `enum`. In the principal TOML implementation, schemas are represented with TOML tables, arrays, and values. For example, `[schema.<name>]` describes the expected structure of `<name>` (or elements in its sequence). Each schema update fully replaces the previous schema with that name. Schemas are suggestions, not validation rules: a schema does not make data invalid, and data does not make a schema invalid. A peer can signal that a field is gone by sending an empty value at its path (see above), or by omitting the field from a replacement schema. The receiving peer decides how to interpret either signal: for example, a UI may stop rendering an omitted field, and a peer may remove the corresponding state, ignore it, or keep it. Schemas can be sent at any time, allowing interfaces or UI renderers to adapt on the fly.

Schemas describe the expected structure of data and provide metadata for tools and user interfaces. They are optional, but useful for guiding how peers interpret and display the data.

This TOML 1.1 example describes `device.motor.rpm` as an integer and uses `description` metadata to explain the field to an interface:

```toml
[schema.device]
type = "object"
properties = {
  motor = {
    type = "object",
    properties = {
      rpm = {
        type = "integer",
        description = "Current motor speed in revolutions per minute.",
      },
    },
  },
}
```



### Partial Update Etiquette & Receiver Autonomy

The protocol establishes conventions for signalling intent (such as partial updates, sequence extension, or empty-container signals), but how a peer internally handles, retains, or invalidates prior state is not strictly mandated. Interpretation is an implicit contract and communication etiquette: a peer publishing an update indicates its intended state changes, while the receiving peer remains free to retain past messages in a conversation history, archive superseded state, or discard entries according to its own policy.

### Reserved Names

CHP reserves a small set of names for protocol-level semantics. In the TOML reference representation, they appear as tables and are treated specially by implementations:

  * `[schema]`
  * `[actions]`
  * `[tools]`
  * `[calls]`

Other names are defined by the application. Reserved names carry protocol meaning; non-reserved names are application-defined state or convenience structures. A peer should not assume that a particular non-reserved name has fixed semantics unless the other peer communicates that meaning through a schema or explicit documentation.

### Tool Definitions

Tools are named capabilities, with the name serving as the unique identifier. Each tool exposes a description and an argument schema using the same constrained JSON Schema subset as state schemas. This is equivalent to an LLM tool-call parameter schema. A peer caches received tool definitions locally. Either peer may publish a definition for a tool name at any time. If a definition with the same name already exists, the new definition fully replaces it. In the TOML reference representation, tools use `[tools.<name>]`, with `description` and an `args` object schema. A tool that takes no arguments may omit `args`; this is equivalent to an object schema with no properties. `id` must never appear in `args.required`.

For example, this definition advertises a tool that takes a target temperature:

```toml
[tools.set_thermostat]
description = "Set the device target temperature."
args = {
  type = "object",
  properties = {
    temperature = {
      type = "number",
      description = "Target temperature in degrees Celsius.",
    },
  },
  required = ["temperature"],
}
```

### Action Horizons

Either peer may publish a list of active tool names representing its current action horizon. An active action can be called any number of times, at any time while it remains active. Each action-horizon update replaces the previous list in full; names omitted from the new list are no longer offered. For example:

```toml
[actions]
active = ["set_thermostat", "shutdown"]
```

A later update replaces that horizon rather than adding to it:

```toml
[actions]
active = ["shutdown"]
```

The TOML reference representation uses the `active` array in `[actions]`. The list may name tools whose definitions the receiving peer has not received; that peer decides how to treat them.

### Interaction Etiquette

Either peer may publish updates at any time. An action remaining active does not mean that every invocation is appropriate: peers should follow the rules of the interaction, even when those rules impose limits that CHP does not express. For example, in a turn-based game, peers should wait for each other's turns rather than play repeatedly just because a move remains active.

An application may require one-shot actions or a choice among alternatives, but CHP does not yet define these action types. Such requirements are part of the application agreement between peers, not enforced by CHP.

Updates and calls can cross in transit: a peer may invoke an action based on a horizon it received just before that horizon changed. Applications should account for such races and agree how to handle stale calls; CHP does not prescribe a resolution.

### Dual Roles

CHP is duplex and does not enforce a particular server-client relationship: either peer may publish state, schemas, tools, and actions, and either may invoke the other's offered actions in the same session. A peer that does not support processing a particular kind of update may ignore it, considering it a breach of etiquette.

### Tool Invocations

An invocation transmits a tool name and its arguments. A call is an event, not persistent state: each call triggers a new, independent invocation rather than replacing a prior one. In the TOML reference representation, calls use array-of-tables entries named after the tool, such as `[[calls.<tool_name>]]`, with arguments as keys in the entry.

In that representation, an entry with no keys, such as `[[calls.shutdown]]`, is an invocation without arguments. Apart from the optional `id`, every key in a call entry is a tool argument.

```toml
[[calls.set_thermostat]]
id = "1234"
temperature = 22
```

### Optional Call Correlation (`id`)

To track tool calls and state across multiple invocations, a tool may advertise an optional `id` argument in `args.properties`. An `id` must never appear in `args.required` as not every peer may support generating random identifiers. Any peer should consider random identifiers. Use of an `id` is not mandatory, and peers should consider that the other peer may not support one. It is also advisable to maintain a separate index or mapping in the internal state and to limit the area of effect of an `id` only in the CHP interaction context.

## Protocol Execution Trace

The following examples are illustrative. They show one possible way to use CHP in practice, not a mandatory serialization or state-management contract.

The following sequence uses TOML, the principal reference representation, to illustrate a mixed-mode session between two peers, one of which controls an automated espresso machine.

```toml
# Peer A:

[schema.state]
type = "object"
properties.current = { type = "string" }

[state]
current = "IDLE"

[tools.heat_boiler]
description = "Heat water to target temperature"
args.type = "object"
args.properties.temp_c = { type = "integer", description = "Target temperature in degrees Celsius" }
args.properties.id = { type = "string", description = "Optional call correlation ID" }
args.required = ["temp_c"]

[tools.check_reservoir]
description = "Check water level in reservoir"

[tools.shutdown]
description = "Power down the system"

[actions]
active = ["heat_boiler", "check_reservoir", "shutdown"]
```

```toml
# Peer B:
# state = { current = "IDLE" }

[[calls.heat_boiler]]
temp_c = 93
id = "call_uuid_88f1"
```

```toml
# Peer A:

[schema.state]
type = "object"
properties.current = { type = "string" }
properties.message = { type = "string" }
required = ["current"]

[state]
current = "HEATING"
message = "Boiler active. Target: 93C."

[requests.boiler_call_88f1]
id = "req_7742"
status = "STARTED"

[tools.cancel]
description = "Cancel the current operation"

[tools.query_temp]
description = "Read the current boiler temperature"

[actions]
active = ["cancel", "query_temp", "shutdown"]
```

```toml
# Peer B:
# state = { current = "HEATING", message = "Boiler active. Target: 93C." }
```

```toml
# Peer A:

[state]
current = "THERMAL_READY"
message = "Temperature stabilised."

[requests.boiler_call_88f1]
id = "req_7742"
status = "COMPLETED"

[tools.standby]
description = "Enter standby mode"

[tools.grind_beans]
description = "Grind coffee beans"
args.type = "object"
args.properties.grams = { type = "number", description = "Weight of beans in grams" }
args.required = ["grams"]

[tools.dispense_water]
description = "Bypass water volume"
args.type = "object"
args.properties.ml = { type = "integer", description = "Water volume in millilitres" }
args.properties.temperature = { type = "string", enum = ["hot", "cold"] }
args.required = ["ml", "temperature"]

[actions]
active = ["grind_beans", "dispense_water", "shutdown"]
```

```toml
# Peer B:

[[calls.shutdown]]
```

```toml
# Peer A:

[schema.state]
type = "object"
properties.current = { type = "string" }
# The replacement schema omits 'message'; a UI may stop displaying it.

[state]
current = "SHUTTING_DOWN"

[actions]
active = []
```

### Sequences and Empty Containers

```toml
# Peer A:

[device.motor]
rpm = 1200

[[device.events]]
kind = "start"
```

```toml
# Peer B:
# device = { motor = { rpm = 1200 }, events = [{ kind = "start" }] }
```

```toml
# Peer A:

[[device.events]]

[device.motor.limits]
max_rpm = 3000
```

```toml
# Peer B:
# device = { motor = { rpm = 1200, limits = { max_rpm = 3000 } },
#            events = [{ kind = "start" }, {}] }
# The field-less [[device.events]] entry appended an empty object.
```

```toml
# Peer A:

device.events = []
device.motor.limits = {}
```

```toml
# Peer B:
# A peer that reads empty containers as deletions:
# device = { motor = { rpm = 1200 } }
# A peer that keeps them:
# device = { motor = { rpm = 1200, limits = {} }, events = [] }
# Either is valid; 'rpm' is untouched in both.
```

## Architectural Principles

* **Contextual Homeostasis**: A homeostatic system holds one condition steady through small, continual corrections. In CHP, that condition is alignment: each peer keeps its local context in parity with what the other peer publishes. Each message carries only what changed, so a context can shrink as well as grow. The peers only share the conventions for signalling change. Applied consistently, this keeps a runtime-rendered UI or an AI agent's context window current, while retaining each peer's autonomy over it.

* **Peer Agnostic**: AI agents parse tool definitions and action names to make programmatic decisions. Runtime-rendered interfaces can use the same information to present widgets, text inputs, and select fields.

* **Transport Agnostic**: CHP can operate over transport layers such as serial, WebSocket, and TCP sockets. Byte-stream transports such as serial or TCP need a binding-defined way to frame their wire data. Transports that already carry discrete messages provide their own boundaries.

* **Peer Autonomy**: Partial updates, accumulation, and empty-container signals communicate the publishing peer's intent rather than enforcing how the receiving peer manages its context. Each peer decides whether to preserve history, archive superseded state, or discard data.

## Application-Level Error State Modeling

CHP does not mandate a rigid, protocol-level error structure. Instead, failures and rejected invocations are communicated as application-level state transitions. An application may update fields such as `state.status = "ERROR"`. A state may be global to the session, while an informal `[requests.<key>]` map can carry the current state of each request. The map key is a local context key, while the request object's `id` identifies the request; they may differ. This structure is optional, and its fields and representation are application-level choices. Peers may keep their own audit trails; CHP does not require published history. For example:

```toml
[requests.req_9910]
id = "req_9910"
status = "ERROR"
code = "INVALID_ARGUMENT"
message = "The motor driver is not responding."
target_call = "relate"

[state]
status = "ERROR"
error = "The service is unavailable."

[actions]
active = ["insert_entry", "relate", "show", "find"]
```

Interfaces, CLI applications, and AI agents inspect these updates and decide locally whether to display the error, write it to `stderr`, retry the call, or take another action.

## Open Questions and Future Work

* **Schema Refresh / Rehydration**: The protocol currently has no explicit mechanism for requesting a missing or out-of-date schema, or for recovering state after a missed update. Partial updates assume that every earlier message was applied, so a peer that misses one or restarts falls out of step, often without noticing, and has no protocol-level way to ask for a correction. This leaves a gap in the Contextual Homeostasis principle: corrections reach a peer, but it cannot report drift. A future version should define how a peer asks for a schema refresh or a full state snapshot without guessing state structure.

* **Retained Definitions**: The protocol currently has no explicit deletion mechanism for schemas or tools. Long-lived sessions that continuously introduce uniquely named definitions may therefore retain unnecessary peer-local state and cause a memory leak. Implementations should consider session limits or local eviction.

* **Schema Definition**: The precise schema vocabulary and validation rules are still intentionally loose. A future version should specify the supported JSON Schema subset, including arrays, nullable values, and handling of invalid data. Implementations should preserve unknown schema keywords when relaying schemas.

* **Concurrency and Race Handling**: The article describes action lists and state transitions, but it does not yet define a formal model for stale action horizons, overlapping calls, or race conditions across dynamic updates.

* **Action Types**: Active actions may be invoked repeatedly while active. A future version may also define one-shot and choice actions; their semantics are not yet specified.
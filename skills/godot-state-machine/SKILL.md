---
name: godot-state-machine
description: Implement Godot finite state machines for complex objects — enum, node, and resource patterns; hierarchical/parallel when needed. Use when behaviour has clear states with enter/exit.
---

# Godot State Machine

Follow [game-composition](../game-composition/SKILL.md) for state, behaviour, and decision-making responsibilities. Inspect the project's existing stacked state machine first and reuse its API. The contract below illustrates a node-based machine; it does not replace the project's implementation.

Related: `godot-components`, `godot-scene-organization`.

## Pick a shape

Use an enum only for very simple state. Prefer the existing state machine once behaviour needs enter/exit handling or several state-dependent rules. Choose based on behaviour complexity, not a fixed number of states.

Consider hierarchical or parallel machines only when the existing model needs them. Resource-configured state data can help when transitions and parameters need Inspector editing.

## Node finite state machine (preferred for complex objects)

```
entity (root script = public API)
└── state_machine
    ├── idle
    ├── run
    └── attack
```

Contract:

- `State`: `enter` / `exit` / `physics_update` / `handle_input` (as needed)
- `StateMachine`: owns current state, `transition_to`, forwards process/input only to current
- Root exposes `open()`, `take_damage()`, etc.; implementation lives in states
- When root events happen: `state_machine.get_current().on_work_performed()` (or similar)

```gdscript
# root — public API only
func take_damage(amount: int) -> void:
  state_machine.get_current().on_damage_taken(amount)
```

Expose state changes for presentation components to observe. Keep playback inside the rig. Ordinary simulation states should progress with presentation disabled. A state whose action is intentionally timed to a performed gesture can subscribe to the rig's contact or finish signal.

Internal timers for state duration/cooldowns: create in code per `godot-scripts-rules` Timers rule — do not `@export` a Timer for encapsulated timing.

## Naming and sequencing states

Name a state for what the actor is doing. Two operations can have distinct state nodes and share a script if their behaviour differs only by an export or a target. For example, tightening and loosening a bolt can share the same turn-tool behaviour. Separate the scripts when their preconditions, interruption or completion paths diverge. Visuals can select a pose from the state name and carried equipment without inspecting the target's internal phase.

In a stack, push a temporary action that should return to its caller, replace when the previous action is over, and enqueue follow-up work when the current action must finish first. Check the project's stack ordering and when entry and exit hooks run. A deferred transition can leave an outgoing state connected for the rest of the frame.

```gdscript
# A temporary state listening for the gate it requested to open.
func enter() -> void:
  gate.opened.connect(_on_opened)
  gate.open()

func exit() -> void:
  gate.opened.disconnect(_on_opened)

func _on_opened() -> void:
  if is_current():
    state_machine.pop()
```

Subscribe before issuing a request that could signal synchronously. If the machine applies stack changes immediately and runs lifecycle hooks later, dispatch updates only to the state whose entry has completed. Check this by interrupting an action in a callback and ticking once before the deferred transition runs.

## Hierarchical / parallel

Flat state machine exploding (movement × combat × …) → split:

- **Hierarchical** — parent states own sub-machines (`on_ground` → idle/walk/run)
- **Parallel** — separate machines per concern (movement + combat); one owner per writable field (e.g. only movement sets `velocity`)

See [hierarchical-and-parallel.md](references/hierarchical-and-parallel.md).

## Resource-configured (brief)

Export `Array[StateData]` (name, animation, speed, allowed transitions). Runtime looks up the active entry and validates `transition_to`. Keep executable logic in nodes; Resources stay data.

## Footguns

- Transition loops that re-enter forever in one frame
- Logic still piled on root while "having" a state machine
- Parallel machines fighting over the same property
- Unjustified `_process` in every state — prefer signals/input hooks; physics update only when movement needs it
- Enum state machine that grew past its complexity budget without extracting states
- Forgetting `exit` before `enter` on transition (leaked timers/tweens/anim state)

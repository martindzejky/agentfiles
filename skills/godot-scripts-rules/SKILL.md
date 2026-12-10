---
name: godot-scripts-rules
description: Godot GDScript conventions for typing, signals, timers, naming, and composition. Always apply when creating, editing, or reviewing *.gd or *.gdscript files.
user-invocable: false
paths:
  - '**/*.gd'
  - '**/*.gdscript'
---

# General approach

Write stupidly simple code, not something too smart or complicated. Prefer easy solutions. Use Godot's and game dev's best practices and latest functions.

Use APIs supported by the project's installed Godot. Check its matching documentation when an API differs from the current stable docs; do not upgrade the project just to use a newer helper.

Build composable, signal-driven Godot gameplay systems with strict type safety. Use nodes for scene composition, engine callbacks, and behaviour that needs a place in the tree. A calculation over typed inputs can be a static function. Give a tree-independent order, plan, or mutable record a RefCounted lifetime when several consumers need the same instance. Design signal architectures that decouple systems without losing type safety. Apply static typing to eliminate silent runtime failures.

Every variable, function parameter, and return type must be explicitly typed. Use `:=` for inferred types only when the type is unambiguous from the right-hand expression. Use typed arrays (`Array[EnemyData]`, `Array[Node]`) and typed dictionaries (`Dictionary[StringName, ItemData]`) when their contents have known types.

Usually one root script is enough for simpler objects. Split functionality out into components once there's reusable functionality.

Check a few existing scripts in the codebase to see the used syntax, patterns, and formatting. If anything is unclear or you need to learn more, consult the built-in Godot documentation context, and ask the user.

Use 2 spaces for indentation, don't use tabs.

# Comments

Use comments very sparingly and intentionaly. Only use them when a complex block needs further explanation and it is not clear from the code itself, or when a decision needs to be written down. Prefer single line comments in lowercase. When editing existing code, preserve existing comments that are still relevant, do not delete them.

Here's how comments look:

```
# generic comment
print('hello')

## JSDoc-like comment for the thingie below
@export var property: Type
```

# Naming and functions

Use single quotes! Use underscore_case for file names, variables, functions, and signals. Use PascalCase for `class_name` / type names. Use CONSTANT_CASE for constants and enum members. Node names follow `godot-scenes-rules` (lowercase underscore). These functions should always start with a leading underscore:

- built-in callbacks such as `_ready` or `_process`
- script's private functions that should not be exposed to other scripts
- signal callbacks

If a function parameter is required but not used in the body, prefix it with an underscore:

```gdscript
func _process(_delta):
  pass
```

This does not apply to for loops!

For movement, geometry, and other multi-step calculations, name the values a designer would discuss while tuning them. Distinguish the requested value, the constrained target, and the step applied this frame. Keep the sequence together when each operation explains the next. Extract a helper when it names a separate decision or serves another caller.

```gdscript
# the caller chooses the opening speed for this mode, in radians per second
func advance_lid(target_angle: float, speed: float, delta: float) -> bool:
  var remaining_angle := target_angle - rotation
  var max_step := speed * delta
  rotation += clampf(remaining_angle, -max_step, max_step)
  return is_equal_approx(rotation, target_angle)
```

Document the meaning of a boolean result, coordinate space, units, or who supplies a tuning value when the signature leaves room for doubt. Explain a clamp or special case through its observable effect, such as stopping a door from swinging past its latch at low frame rates. In a readability-only change, preserve operation order, thresholds, and units.

# Signals

Name signals in past tense for events that already happened: `door_opened`, `health_changed`, `item_collected`, not commands like `open_door` or `on_hit`.

Signals should always be hooked up in the scene files if possible and not in the scripts and `_ready` functions. The exception is for dynamically instantiated objects, those cannot be set up in the editor. Never connect a signal to a method that does not exist at connection time. Prefer typed Callables / `is Type` checks over `has_method()` for gameplay APIs.

# Timers

Timers are a deliberate exception to the usual editor-wired setup. If a timer is internal to a script's own behaviour, such as a state duration, cooldown, retry delay, repeating tick, or other encapsulated timing logic, create and own the `Timer` in code instead of exporting a `Timer` reference and wiring it in the editor.

Export or define only the timing value the script needs, usually in seconds, and let the script create the child timer, configure it, connect `timeout`, and start or stop it as needed.

Set up an internal timer only once and reuse it. Do not create multiple child timers by accident when re-entering a state or calling setup repeatedly.

Keep editor-assigned references for actual external dependencies such as sprites, components, shapes, and other scene parts. This timer rule is about keeping self-contained script logic simple, not about avoiding scene composition in general.

```gdscript
@export var tick_interval_sec := 1.0

var _tick_timer: Timer

func _ready() -> void:
  _tick_timer = Timer.new()
  _tick_timer.wait_time = tick_interval_sec
  _tick_timer.one_shot = false
  _tick_timer.timeout.connect(_on_tick_timer_timeout)
  add_child(_tick_timer)
```

# Setters

Here's a common setter pattern used a lot in UI scenes but also elsewhere. Notice that you do not need a separate variable, assigning to the same name in the setter works correctly. Getter is often not even required since by default it just returns the inner value. Follow it in your code:

```gdscript
var structure_data: StructureData:
  set(value):
    structure_data = value
    _update_ui()
```

# Signals over `_process`

Prefer reacting to signals over polling in `_process` whenever possible. If a value only changes in response to a discrete event (resource changed, tool switched, etc.), connect to that event's signal and update there. Reserve `_process` for things that genuinely need per-frame updates, like following the mouse cursor or running physics interpolation.

# Updates as needed instead of `_process`

Do **not** use `_process` / `_physics_process` to "keep things in sync." Prefer `_ready`, signals, or explicit on-change calls. Parent transforms already move children. Reserve per-frame updates for things that actually change every frame (mouse follow, script-driven animation, interpolation). If you're about to sync in `_process`, stop and justify why.

# Input and physics

Prefer `_unhandled_input` (or `_input` when you must run before UI) for discrete actions such as jump, interact, or pause. Prefer `Input` polling in `_physics_process` for held / analog movement, and call `move_and_slide()` there — not in `_process`. `Input.is_action_just_pressed()` works for the current frame or physics tick, but global polling ignores UI event consumption. Use callbacks for event routing and buffer actions when gameplay needs a longer input window.

# Runtime node setup

When creating nodes in code, set name, transforms, exports, and other initial values _before_ `add_child()`, unless the property truly requires the node to already be in the tree (for example some global-position cases).

# Distance comparisons

Always prefer `distance_squared_to()` over `distance_to()` unless you really need the precise distance. For comparisons, sorting, and nearest-neighbor queries, compare squared distances instead — it's more performant and mathematically equivalent for ordering.

# Math footguns

- Prefer `move_toward(current, target, delta * speed)` over `lerp(current, target, speed * delta)` when you need to actually reach the target. `lerp` with a delta factor never fully arrives.
- Use `lerp_angle()` / `rotate_toward()` for angles so you don't take the long way around.
- `Vector2.ZERO.normalized()` returns zero, but near-zero lengths can lose precision. Use `is_zero_approx()` when a meaningful direction is required.

# Await and callables

- After `await`, check other referenced nodes with `is_instance_valid()` if they could have been freed, and confirm the operation is still relevant. A guard on `self` cannot rescue a coroutine whose owning script instance was freed; keep the operation on an appropriate owner and cancel stale work.
- Do not `await` in `_ready()` when child order / sibling readiness matters — prefer signals, `call_deferred`, or explicit setup from the parent.
- Lambdas capture local variables by value when created. Captured arrays, dictionaries, and objects still share their referenced contents. Use `Callable.bind()` when explicit callback arguments are clearer.
- Static variables on a script persist across scene changes; they are not reset like an autoload free/recreate. Don't use them as a substitute for scene or autoload state.

# Exported properties

Usually, all script's `@export` props must always be assigned in the object's scene file, and you can assume that (or assert when appropriate). It is part of setting up the object's scene properly. Only when a prop must obviously be optional, you have to check for its existince in code using `if`. Otherwise just assume that it exists.

# Reparenting

When moving a node that is already in a tree from one parent to another, this can be done easily using one command:

```gdscript
node.reparent(new_parent)
```

By default this preserves the global transform for `Node2D` / `Node3D`, but only the position for `Control`. Pass `false` as the second parameter when preservation is not needed.

# Ternary operators

Ternary operators in gdscript look like this:

```gdscript
y += 3 if y < 10 else -1

var fruit = (
  "apple" if count == 2
  else "pear" if count == 1
  else "banana" if count == 0
  else "orange"
)
```

# Required vs optional references

Do not add conditionals for variables which are assumed to exist and are required. Only use conditional checking for stuff that is actually optional, i. e. some objects do have it set and some don't.

As an example, the code below is not good. When the object enters tree, we get and assign the target and there's even an assertion for it, which means that we assume that this variable is set the whole time and is needed by the script. Therefore, the `if` check in the exit tree is not only redundant, it is dangerous! If a variable is required, let's not check it using `if`, it should always be set. And if it isn't for some reason, that's a bug and should crash the game so I can fix it.

```gdscript
func _enter_tree() -> void:
  _target = get_parent() as Interactable
  assert(_target, 'Target not found')
  # ...


func _exit_tree() -> void:
  if _target:
    # ...
```

# File paths

Never hard-code file paths! Instead use `@export var` and assign in scenes.

# Resources for data

Node composition is for behaviour and scene structure, not for pure data. Prefer `class_name X extends Resource` for defs, stats, tables, and tunables. Keep scene behaviour on nodes. A runtime model can own mutations and signal its consumers without joining the scene tree.

Loaded resources are cached by path. If an instance needs private mutable state, choose the duplication depth deliberately — see `godot-resources`. Do not write per-instance runtime state into shared definitions.

# Global classes

Prefer Godot global classes registered with `class_name` when extending project scripts. Do not extend scripts by `res://...` path.

If you add, rename, or start using a new `class_name`, use the `godot-cli` skill to refresh Godot's editor-managed project state before relying on that class from other scripts or scenes. Do not "solve" missing registration by switching to path-based `extends`.

# Isolation and composition

Compose scene objects from nodes and prefer composition over inheritance. Design scenes to be as independently instantiable as possible: no hard assumptions about parent node type or sibling existence. When a scene needs external setup, expose `@export`s / signals for the parent to inject.

Use `_ready()` for initialization that requires the node to be in the scene tree. Disconnect in `_exit_tree()` when a listener should stop receiving events after leaving the tree; Godot disconnects ordinary method connections when the receiver is freed. `CONNECT_ONE_SHOT` limits a connection to one emission. Use `queue_free()` for safe deferred node removal.

Objects in the game are usually isolated from each other and only interact with each other by calling the other object's public methods (i.e. a unit calls `open()` on a door).

# Autoloads and global access

Be careful with autoloads and do not overuse them. Introducing a new autoload must be justified and reviewed with the user.

If you add or register a new autoload in the project, use the `godot-cli` skill to refresh Godot's editor-managed project state before relying on it elsewhere.

Utilize one global event bus autoload for distant / cross-scene game events. Prefer scene-local signal wiring or parent mediation inside a single scene.

Utilize Godot's node groups for reference-free announcements (all units should receive a tick) and decoupled global access (a manager should update its state). This can be done easily in script:

```gdscript
get_tree().call_group('units', 'tick', 1)
```

# Object logic

Follow [game-composition](../game-composition/SKILL.md) for the underlying architecture.

## Simple objects

Simple objects usually have one script on the scene root. It defines the object's `class_name`, public state, methods, and signals, and implements its behaviour. Extract small reusable behaviours such as squash, shake, or wind sway into child components.

## Complex objects

The root script defines the public type and API, can hold public or shared state, and glues the components together. Components implement the behaviour. For state-driven objects, that behaviour lives in the states, which interact with the root's shared state as needed.

Public methods on the root delegate to components or notify the current state, such as `state_machine.get_current().on_work_performed()`. Use the project's actual state machine API; see [godot-state-machine](../godot-state-machine/SKILL.md).

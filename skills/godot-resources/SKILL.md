---
name: godot-resources
description: Use Godot Resources for data — sharing vs duplicate, Make Unique, no logic in Resources. Use when defining stats, items, tables, or tunables.
---

# Godot Resources

Expand on `godot-scripts-rules` Resources section. Choose the representation by who authors it, who shares it, and how long it lives.

Related: `godot-components`, `godot-dependency-injection`. After new `class_name` Resources, refresh with `godot-cli`.

## When

Defs, stats, loot tables, tunables, catalogs — anything Inspector-editable and shareable without living in the scene tree.

| Prefer Resource   | Prefer Node / other                             |
| ----------------- | ----------------------------------------------- |
| Item / enemy defs | Per-frame behaviour                             |
| Balance tables    | Scene structure                                 |
| Shared tunables   | Global mutable session state (careful Autoload) |
| Event payloads    | Player save files from disk (see security)      |

Prefer Resources over Dictionaries/JSON for typed project data.

```gdscript
class_name ItemData
extends Resource

@export var id: StringName
@export var display_name: String
@export var icon: Texture2D
@export var max_stack: int = 1
```

Wire with `@export var item: ItemData` for scene-assigned data.

## Share vs unique

Exported/loaded Resources are **shared by path**. Mutating one instance mutates everyone holding that path.

| Data                                                 | Action                                                  |
| ---------------------------------------------------- | ------------------------------------------------------- |
| Read-only defs (item blueprint, balance sheet)       | Share                                                   |
| Per-instance mutable runtime state                   | Duplicate with the depth required by the resource graph |
| One scene needs different nested sub-resource values | Editor **Make Unique** on the sub-resource slot         |

```gdscript
@export var stats: EnemyStats

func _ready() -> void:
  stats = stats.duplicate()  # private top-level fields; nested data stays shared
```

See [sharing-vs-unique.md](references/sharing-vs-unique.md).

`duplicate(true)` also copies nested containers and internal subresources, but external Resources can remain shared. Use `duplicate_deep(Resource.DEEP_DUPLICATE_ALL)` only when those external Resources must be private too. `resource_local_to_scene` provides a local resource copy when a packed scene is instantiated. Custom Resources with required `_init()` arguments cannot be duplicated by these methods.

## Definition, runtime instance, and spawn catalog

Keep authored defaults shared when independent game objects use the same content. If each instance accumulates different progress, create a small runtime object for that progress. Duplicating the entire definition is useful when the authored fields themselves need to vary.

```gdscript
class_name ResearchOrder
extends RefCounted

signal advanced(points: int)

var topic: ResearchTopic  # shared Resource
var points: int = 0

func advance(amount: int) -> void:
  points += amount
  advanced.emit(points)
```

The owner creates an order per request and passes the same order to the scheduler and its view. Signals work on a RefCounted. Choose a Node when the instance needs engine callbacks, transforms, or a scene lifetime.

When a scene already references its definition and a menu also needs the spawn or preview scene, place those scene references on a separate catalog entry. The entry points to the definition and the scenes. The placed object's scene binds its own definition, so it also works when instantiated directly. Inspect an existing instance through its definition. This keeps the asset dependency graph acyclic. A definition used only as a table of numbers can stand alone.

For a growing catalog edited entry by entry, give each entry its own asset and store references in the collection. This keeps a balance edit local. A small fixed list can stay on its owner.

## Keep editor feedback and gameplay in agreement

When one authored radius controls both a placement preview and runtime collision, keep the value on its definition. A custom Resource setter can call `emit_changed()` so a tool component requests a redraw after an Inspector edit. Draw the preview from the value. Apply it to an instance-local shape in time for the first runtime reader. Writing into a shared shape changes the effective radius of other instances. Hand-author a shape directly when nothing else needs the value.

## No logic in Resources

No `_process`, no `get_tree()`, no input, no node queries. Put behaviour on nodes; Resources expose fields (pure data transforms that only touch their own fields are fine).

## Security

Do **not** load untrusted `.tres` / `.res` for user save data — they can embed scripts. Use JSON/binary or a safe format for player saves; keep `.tres` for trusted project content.

## Choose by lifetime

| Need                                                       | Representation                                          | Owner                                 |
| ---------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------- |
| Inspector-authored tuning shared by variants               | Resource                                                | Content author or scene               |
| Live state or calculation with no tree lifecycle           | RefCounted, or a static function for a pure calculation | The simulation object that creates it |
| Scene wiring, transforms, input, or engine frame callbacks | Node                                                    | The containing scene                  |

## Footguns

- Writing runtime HP into a shared enemy `.tres`
- Monolithic `GameConfig` Resource — split by domain
- Scene-assigned Resource deps without `@export` (prefer Inspector wiring over ad-hoc `load` in `_ready`)
- Path-based `extends` instead of `class_name`
- Shallow `duplicate()` when nested Resources still need isolation

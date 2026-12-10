---
name: godot-procedural-generation
description: Design or review Godot world, layout, and content generation when reproducible choices, placement guarantees, or ownership of generated data affect gameplay.
---

# Godot procedural generation

Start with the decision the player needs the generator to get right. A trail assembled one segment at a time may only need a list of compatible endpoints and a random choice. A map that must put a key within walking distance of the entrance needs connectivity before it places content.

## Build in the order the decisions depend on

- Let the owning scene supply authored configuration, select the seed, call the passes in order, and instantiate views after the required passes succeed. Keep the sequence visible in one function. Introduce a new pass when it produces a meaningful result with its own inputs or invariants.
- Use a static function for a calculation such as building adjacency from cells. Use a short-lived `RefCounted` when several steps share an RNG, frontier, results, or diagnostics. Keep scene setup, picking, and rendering on nodes.
- Make gameplay topology explicit before deriving visual geometry. If rounding a corner makes two areas touch on screen, preserve the original travel relation unless the design makes that contact traversable. Use the same derived outline for the visible surface, its highlight, and its pick shape when the player expects them to coincide.

## Decide what the seed reproduces

Choose the seed once per run and pass it to the operations that promise replay. Preserve random draw order within that contract. A new palette draw inside the room-placement loop can move every later room. Sample decoration after placements, or give it its own RNG when it needs to run independently. Purely cosmetic variation may stay unseeded if visual replay is unnecessary.

A scene-authored noise profile can be shared by multiple worlds. Seed a private copy for the current run:

```gdscript
@export var height_profile: FastNoiseLite

func make_height_field(run_seed: int) -> FastNoiseLite:
  var noise := height_profile.duplicate() as FastNoiseLite
  noise.seed = run_seed
  return noise
```

## Give required placements first choice

Validate authored inputs such as duplicate IDs, invalid ranges, or references missing from the configured pool. Then distinguish three cases:

- **Required.** Reserve scarce locations before ordinary placement can consume them. For a key reachable within three moves, measure graph distance from the entrance and exclude unreachable cells. If no eligible cell remains, identify the requirement and constraint, discard partial assignments for the failed plan, and stop before creating its views.
- **Target.** Count reservations toward the requested total. If growth competes for space, reserve starts before growing any one group. An undersized optional group can be a valid result. Report the shortfall when the designer needs to tune it.
- **Remaining capacity.** Reuse the same eligibility check for random fill, including uniqueness, capacity and compatibility. An empty optional slot is preferable to an impossible assignment.

Ordered greedy placement works when author order expresses priority. It can exhaust a cell that a later requirement needs even when a solution exists. If the design promises a solution whenever one is possible, that stronger contract needs a different placement strategy.

## Give results an owner

When several consumers need the result, let the world own the generated records. Keep authored definitions shareable, treat completed placement as fixed for the session, and put changing quantities or occupancy on separate runtime state. Inject the exact record and state before the view enters the tree so `_ready()` can read both. A debug inspector and gameplay UI can then observe the same world through different scenes.

When neighbor links use array indices as IDs, keep those indices stable for the generation's lifetime. Preserve omitted slots or explicitly remap every dependent link before compacting. IDs also avoid reciprocal strong references between `RefCounted` neighbors. Give cross-session saves a separately defined identity contract if they require one.

## Verify what matters to play

Start with a tiny hand-built layout that makes the rule visible. Try one impossible requirement and inspect the diagnostic and leftover state. With a fixed seed, repeat generation and compare the promised properties, such as placement order, reachability, and capacity. For a scene wiring change, build two worlds from the same configuration. Each view should see the state its own world updates, and changing one world's supply should leave the other's supply intact. Keep adjustable playground settings outside fixtures that are meant to be stable.

---
name: godot-gameplay-smoke-tests
description: Author or review a headless Godot regression test for a gameplay loop, tick-driven simulation, or scene handoff. Use when a persistent test needs real scene wiring, a bounded wait, and an observable pass or failure.
---

# Godot gameplay smoke tests

Pick one regression the project should keep catching. Describe the starting condition, the action the player or system takes, and the result another owner must observe. A delivery test ends when the recipient has the goods. A refund test ends when the payer has the goods back. A boot scene that exits after a few seconds covers startup only.

## Build the fixture

- Follow the project's test entry point. A small scene with a driver on its root works well for interactions between authored objects. A headless `SceneTree` script can exercise a data round trip without a playable scene. Keep one-off exploration in a scratch fixture.
- Instance the real participants and wire the driver's typed exports in the editor. If the risk is in the playable scene's connections, instance that scene and override only its starting conditions.
- Set initial stock, positions, durations and random seed before the participants enter the tree. A child can copy an exported duration into its timer before the test parent's `_ready()` runs.
- Stage prerequisites, then take the ordinary command path. Exercise a reverse or refused action when it exposes the bug, such as a second purchase consuming the same funds. A command-level test leaves input routing and visual feedback for a playtest.

## Advance to an observable result

For a discrete simulation, pause automatic advancement and drive its normal tick boundary. Check the state before work, after the first tick and at completion when those phases have distinct meaning. This proves the consumers of the clock. Use a running clock if scheduling itself is at risk.

For a live simulation, read the current state before waiting on a signal. A command can emit synchronously, and a shared change signal can fire for an unrelated item. Recheck the predicate on every wake-up. If a signal fires midway through the producer's mutation, wait for its settled event, or one process frame when the remaining mutation is known to finish in that frame.

For example, a fixture with a dispatcher and a destination bin can verify a delivery like this. The domain objects stand for the game's own typed dependencies.

```gdscript
func _ready() -> void:
  _fail_on_timeout()
  var initial_count := bin.get_count()
  if not dispatcher.request_delivery():
    push_error('Expected the stocked dispatcher to accept one delivery')
    get_tree().quit(1)
    return

  while bin.get_count() == initial_count:
    await bin.count_changed

  if bin.get_count() != initial_count + 1:
    push_error('One delivery should add one item to the destination')
    get_tree().quit(1)
    return
  get_tree().quit(0)


func _fail_on_timeout() -> void:
  await get_tree().create_timer(10.0, true, false, true).timeout
  push_error('Delivery never reached the destination')
  get_tree().quit(1)
```

The last timer argument makes the watchdog independent of simulation speed. Choose its budget for the fixture and leave the outer process timeout enough time to capture a specific failure. A stalled main thread also stalls scene timers, so a suite running separate processes benefits from an outer timeout.

## Choose assertions that survive valid changes

- Check an exact quantity for a fixed transfer. For variable yields, check the invariant that catches the loss. A refund or random bonus can legitimately restore the starting balance.
- For scene replacement, enter the transition with meaningful work in flight. Retain the old owner and outstanding work, then inspect them after the new scene starts. Check that the old owner was freed, its reservation settled, and the new owner registered. Include final shutdown if the scene also changes shared viewport or input state.
- Give failures a useful message and an explicit failing exit. Confirm how the runner discovers tests. When every scene under a directory is executed, helper fixtures there also need a standalone completion path or a location outside discovery.

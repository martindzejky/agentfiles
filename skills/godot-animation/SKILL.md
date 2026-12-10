---
name: godot-animation
description: Author Godot animations with AnimationPlayer and AnimationTree, compose independent visual layers, and synchronize animation events. Use when editing clips, blends, or animated scene hierarchies.
---

# Godot Animation

## Instructions

- Prefer `AnimationPlayer` for multi-track clips (frames + hitboxes + SFX + methods). Prefer `AnimatedSprite2D` only for simple frame-only characters.
- Prefer `AnimationTree` when you need blends or state transitions; keep clips on a sibling `AnimationPlayer`.
- Prefer lowercase node names: `sprite`, `animation`. Prefer scene-wired `animation_finished` when the connection is static.
- Use a Call Method track when an authored frame determines the timing of an action. Have the rig report that moment with a signal. Gameplay owns the result.

## AnimationPlayer vs Tree

| Node              | Use                                                    |
| ----------------- | ------------------------------------------------------ |
| `AnimationPlayer` | play/stop/queue one clip; one-shots; simple idle/walk  |
| `AnimationTree`   | travel between states, BlendSpace1D/2D, layered blends |

Start with Player. Add Tree when `play()` snaps or you need continuous blend params.

## Independent animation layers

- Give each animated property one owner unless an explicit blend combines its inputs. Separate AnimationPlayers or scripts should not compete for the same transform.
- When independent effects must compose, put them on separate transform nodes. For example, `attachment → hover → reaction → sprite` lets attachment placement, lifting, and a punch effect combine without overwriting each other. Use only the layers the object needs; each layer does not need its own script.
- Choose the rotation/scale pivot before authoring keys: a hinge, grip, or grounded base can be more appropriate than the sprite center.
- Combine simultaneous poses such as locomotion and equipment through AnimationTree blends and track filters. Mirroring or facing logic can live separately when it owns different properties; reset tracks must respect those boundaries too.
- A visual rig's root controls its animations and internal nodes. Gameplay calls its public pose/direction API rather than manipulating bones, sprites, or blend parameters directly.

For procedural effects and cancellation on shared properties, see `godot-tweens`.

## Playback

```gdscript
@export var animation: AnimationPlayer

func _physics_process(_delta: float) -> void:
  if velocity.length_squared() > 0.0:
    animation.play('walk')
  else:
    animation.play('idle')
```

Calling `play()` with the **same name already playing is a no-op** (safe every frame). To restart, `stop()` then `play()`, or `seek(0.0)` / play a different clip first.

```gdscript
animation.play('attack')
animation.queue('idle')
animation.speed_scale = 1.0
```

## Timing a performed action

For ongoing movement or posture, let the rig select a loop from public state and data, such as walking while carrying a box. Keep ordinary simulation timing independent of playback. Use a requested one-shot when the action has an authored contact frame, such as a hand pressing a switch.

Key a method on the rig at contact. Have the active state subscribe before starting the clip and disconnect when it exits. The rig can play a sound or squash at that frame. The state decides whether the switch can still be pressed.

```gdscript
# Rig. Key report_contact() on the contact frame.
signal contact_reached

func report_contact() -> void:
  contact_reached.emit()
```

For a single contact, guard against applying it twice if the finish callback also serves as a fallback. Cancellation may cut the pose short and must release its subscriptions. For a looping action that needs to land on a natural stop, let the rig finish at an authored stop point and report completion. Changing a shared clip's loop setting affects every actor using it.

Sequence steps with gameplay consequences in the state machine. Reserve clip queues for purely visual sequences. When an actor can simulate offscreen, supply its logical action timing independently so hiding the rig cannot strand the state.

## AnimatedSprite2D vs Sprite2D + Player

| Approach                       | Pros                            | Cons        |
| ------------------------------ | ------------------------------- | ----------- |
| `AnimatedSprite2D`             | fast SpriteFrames setup         | frames only |
| `Sprite2D` + `AnimationPlayer` | property tracks, methods, audio | more setup  |

Prefer Player when hitboxes/sounds must sync to the same clip.

```gdscript
@export var sprite: AnimatedSprite2D

func _physics_process(_delta: float) -> void:
  var direction := Input.get_vector('move_left', 'move_right', 'move_up', 'move_down')
  if direction != Vector2.ZERO:
    sprite.play('walk')
    if direction.x != 0.0:
      sprite.flip_h = direction.x < 0.0
  else:
    sprite.play('idle')
```

## AnimationTree travel / blend

- Set `anim_player`, `active = true`, root = StateMachine or BlendTree.
- Cache playback: `anim_tree['parameters/playback'] as AnimationNodeStateMachinePlayback`.
- Prefer `travel('run')` for blended transitions; `start()` jumps immediately.
- Drive blends every frame:

```gdscript
anim_tree['parameters/BlendSpace1D/blend_position'] = blend_amount
anim_tree['parameters/BlendSpace2D/blend_position'] = input_dir
```

## SpriteFrames pitfalls

- Loop idle/walk; leave attack/death non-looping.
- Prefer `set_animation_loop_mode` (`LOOP_NONE` / `LOOP_LINEAR` / `LOOP_PINGPONG`) over deprecated `set_animation_loop(bool)`.
- Wrong track node path → animation “plays” but sprite never changes. Fix paths after renames.
- Non-looping clip + `play()` every physics frame can look stuck at frame 0 if you force-restart; same-name no-op is fine — guard only if you intentionally restarts.

## Pitfalls

| Symptom             | Fix                                          |
| ------------------- | -------------------------------------------- |
| snaps between clips | use AnimationTree + transitions              |
| Tree does nothing   | set `active = true`                          |
| `travel` no-op      | add transition arrows between states         |
| method track silent | exact method name + target path              |
| blend dead          | correct `parameters/.../blend_position` path |

## Optional refs

- [references/sprite-animation.md](references/sprite-animation.md)
- [references/common-pitfalls.md](references/common-pitfalls.md)

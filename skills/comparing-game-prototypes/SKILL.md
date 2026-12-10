---
name: comparing-game-prototypes
description: Compare playable alternatives when the same visible improvement can change a game rule, simulation outcome, or player interaction. Use when deciding which prototype behavior to keep.
---

# Comparing game prototypes

Start with a scene, save, input sequence, or generated seed where a player can tell the difference. Describe the desired improvement and the gameplay relationship each alternative might disturb. A prettier layout might change which spaces connect. A snappier animation might change when damage lands.

- Run the existing behavior and each alternative from the same starting state. Reuse the same settings, controls, and framing. An off setting makes a useful baseline if the prototype already supports one.
- Pick a small observation that distinguishes the designs. For connectivity, query reachable destinations. For timing, record the frame of the gameplay event. Pair that probe with a view or playthrough from the player's perspective.
- Decide which outcomes are requirements and which are tuning targets. When an adjustment would break a required relationship, keep the original value for that case. Record where the target was missed so the designer can judge the compromise.
- Replay the revealing case first, then vary relevant inputs to find where the result breaks down. A fixed seed reproduces starting conditions. Different simulation decisions can still lead to different later layouts or events.

## Worked example

Two approaches make a platform easier to land on. Widening the collision shape also lets the player jump across a shaft that previously required a lift. Extending the landing grace period can help near misses while keeping the lift necessary. Use the same input replay for a near miss and for an attempted shortcut.

```text
probe                          baseline    wider platform    landing grace
near miss lands                no          yes               yes
shortcut reaches upper ledge   no          yes               no
```

In this example, keeping the lift necessary favors landing grace. Check a jump near the limit of the grace period before choosing its duration. If the shortcut is desirable, bring that level-design choice into the decision.

Keep the deciding replay or input settings, the rule that mattered, and the limitation of the chosen approach. A passing test for each implementation only shows that each did what its author intended. Use a shared gameplay probe to decide between them.

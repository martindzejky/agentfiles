---
name: game-work-orders
description: Design queued work in game simulations when orders compete for finite inputs or workers, or when assignment, delivery and cancellation have different owners. Applies across engines.
---

# Game work orders

Start with one playable order. Identify who can promise the inputs, who schedules the workers, and which observed outcome earns the result. These can be methods on existing objects. A shared queue is useful when several activities compete for the same workers.

## Accept the order

- Keep the recipe or offer shareable. Put the destination, quantity actually reserved, assigned workers and progress on this particular order, as needed. Two identical orders may have different yields.
- Let the UI query availability. Recheck it where the simulation accepts the order. When accepting work promises scarce stock, reserve it there. For transport, create a pickup for goods already held for the destination. If none are available, the destination can listen for stock changes and check again. Check once immediately as well.
- Use partial batches only when a smaller result makes sense. A deposit with two units left can fund a two-unit pickup. A recipe that needs three ingredients needs the whole cost before any is spent.
- Reuse existing scheduling and completion when a variant changes only eligibility, location or yield. A small adapter or specialized order is enough. Create a different execution path when the work itself proceeds differently.

For example, this pseudocode assumes accepting a new valid order into the queue always succeeds. If insertion can fail, return its reservation on that path.

```text
request_pickup(source, destination, capacity):
  amount = source.reserve_up_to(capacity)
  if amount == 0:
    return false
  queue.add(Pickup(source, destination, amount))
  return true

on_pickup_finished(pickup):
  pickup.destination.receive(pickup.amount)
```

Local availability changes as soon as the pickup is accepted. Destination stock changes when the pickup finishes. Reading the recipe's nominal capacity at completion would create goods on a partial batch.

If reserving stock emits a synchronous change event, the waiting owner can re-enter its own request before it has enqueued a job or changed state. Check the existing claim for this destination before reserving again. A signal-triggered retry with one outstanding request should produce one claim and one job. Disabling notifications globally would also hide the change from other consumers.

## Assign, advance and settle

For a tick-based simulation where a worker can contribute once per tick, first release ineligible workers, then fill open slots, then advance orders. Resolve trade preferences with the simplest explicit passes the mechanic needs. If a worker finishes early in this tick, assigning them again inside the advancement loop gives them a second turn. Iterate a snapshot if completion removes orders from the live collection.

For physical jobs, identify the actor that can observe success. A carrier can confirm a delivery after the recipient accepts the item. A harvest can finish on the source's harvested event. Release the worker when they become unavailable. Let the owner that withdrew the request cancel it. A worker leaving its state does not establish that the work succeeded or that nobody else can do it.

Remove finished work from the active set and release its workers before notifying listeners that may query the queue. Route the payout through one completion path. When cancellation exists, specify what happens to uncollected reservations and goods already in transit. Follow the game's inventory rules for both.

## Prove the scarce case

Use a small end-to-end example with less than one full batch left. Request it twice, inspect available and delivered stock before work, advance the ordinary work clock, then check the actual payout and location. In a physical delivery system, interrupt a carrier and inspect the job, carried item and reservation independently. These cases expose double promises, double payment and accidental cancellation that a full uncontested batch can hide.

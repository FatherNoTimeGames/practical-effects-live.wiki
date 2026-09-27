[[Home|Home]] > [[Cast & Roster|Cast & Roster]] > [[Mabel|Mabel]]

# Mabel

**Role:** [[Fixer|Cast & Roster]] (Support / Control)  
**Status:** WIP  
**Related:** [[Combat Systems|Combat Systems]], [[Gameplay Core|Gameplay Core]], [[Build Crafting|Build Crafting]]

## Visual Hook

Mabel is an older gardener. She wears worn overalls, a faded sun hat, gloves, and dirt-stained work clothes. Her body has been mutated with creeping vines, small flowers, seed pods, twine-like tendrils, and root grafts. She does not carry a weapon. Her abilities grow from her body and from the ground itself.

Her visual identity should read as:

> She tends the battlefield like a garden. Allies are staked and supported. Enemies that wander are pulled back to their row.

---

## Innate Abilities

Mabel’s abilities are botanical mutations. They do not require innate weapons. Weapons come from looted equipment.

Mechanically, Mabel creates [[Marker|Combat Systems]] objects. Thematically, these are called **Garden Beds**.

### Passive: Trellis Support

Mabel can maintain up to **3 active Garden Beds** at a time.

Allies standing on one of Mabel’s Garden Beds spend only **1 AP** to stand up from [[Prone|Combat Systems]] instead of **2 AP**.

Garden Beds are visible to all units.

Garden Beds cannot be destroyed, removed, or consumed by external effects.

A normal Garden Bed lasts until the end of Mabel’s next turn, unless it is Anchored.

---

### Active 1: Lay Groundcover

**Cost:** 1 AP

Mabel places a Garden Bed on the ground within **8 meters**.

If Mabel already has 3 active Garden Beds, the oldest non-Anchored Garden Bed expires and is replaced by the new one.

A normal Garden Bed lasts until the end of Mabel’s next turn.

If a Garden Bed is Anchored by **Hold the Row**, it remains active until that Hold the Row effect resolves or is cancelled.

**Visual:**  
Mabel presses a cutting into the soil. A patch of low creeping vine spreads outward, dotted with small flowers.

---

### Active 2: Transplant

**Cost:** 2 AP

Mabel selects one ally within **10 meters** and one of her non-Anchored Garden Beds within **10 meters**.

The ally is relocated to that Garden Bed.

The Garden Bed remains in place under the ally.

The ally is not knocked Prone from Transplant unless they were already Prone.

If the ally is [[Grapple|Combat Systems]], the Grapple is broken and the ally is knocked [[Prone|Combat Systems]].

Transplant counts as movement for status purposes. If the ally is affected by [[Blocked|Combat Systems]], Transplant can trigger Blocked normally.

Transplant is a clean relocation effect. It does not use collision raycasting and does not trigger [[Impact Damage|Combat Systems]] by itself.

**Visual:**  
Vines rise from the ground, wrap around the ally, pull them briefly beneath the soil, and spit them out at the Garden Bed.

---

### Ultimate: Hold the Row

**Cost:** 4 AP, spent on activation  
**Cooldown:** 3 turns after the turn on which Hold the Row resolves

Mabel targets one enemy within **10 meters**.

Mabel determines the Anchor Garden Bed:

- If there is an active, non-Anchored Garden Bed within **10 meters** of the target, the nearest such Garden Bed becomes the Anchor Garden Bed.
- If there is no applicable Garden Bed within 10 meters, Mabel places a Garden Bed at the target’s current position. That Garden Bed becomes the Anchor Garden Bed.

The Anchor Garden Bed becomes **Anchored**.

The target becomes [[Blocked|Combat Systems]] until the start of Mabel’s next turn. Thematically, this status is called **Tied**.

Tied has no effect other than creating a pending Reclaim.

If the Tied enemy moves more than **1 meter** by any means before the start of Mabel’s next turn, then at the start of Mabel’s next turn the enemy performs a [[Snap|Combat Systems]] toward the Anchor Garden Bed. Thematically, this Snap is called **Reclaim**.

Reclaim is forced movement, not teleportation. It follows normal collision rules.

If the enemy collides with a wall, hazard, or another unit before reaching the Anchor Garden Bed, normal [[Impact Damage|Combat Systems]] and collision effects apply.

If the enemy reaches the Anchor Garden Bed, they are knocked [[Prone|Combat Systems]].

If Mabel is Disabled or Eliminated before the Reclaim would resolve, Tied ends without Reclaim. The Anchor Garden Bed is released and expires at the end of Mabel’s next turn.

If the enemy does not move more than 1 meter, Tied ends without Reclaim at the start of Mabel’s next turn.

Hold the Row can target Grappled enemies.

**Visual:**  
Mabel throws a seed pod. It bursts on the target, coating them in bright green sap. When Reclaim triggers, vines from the Anchor Garden Bed surge outward, grab the target, and drag them back to the marked patch.

---

## Garden Bed Rules

A Garden Bed is Mabel’s thematic version of a [[Marker|Combat Systems]].

* Mabel can have up to 3 active Garden Beds.
* Garden Beds are visible to all units.
* Garden Beds cannot be destroyed, removed, or consumed by external effects.
* Normal Garden Beds expire at the end of Mabel’s next turn.
* Anchored Garden Beds remain active until their associated Hold the Row effect resolves or is cancelled.
* Anchored Garden Beds cannot be used by Transplant.
* If Mabel places a new Garden Bed while at 3 Garden Beds, the oldest non-Anchored Garden Bed is replaced.
* Garden Beds are not consumed by Transplant.
* Garden Beds are not destroyed by Reclaim.
* Reclaim moves the target to the Garden Bed; it does not remove the Garden Bed.

---

## Tied Status

Tied is Mabel’s thematic version of [[Blocked|Combat Systems]].

* Tied does not prevent actions.
* Tied does not prevent movement.
* Tied does not reduce stats.
* Tied only creates a pending Reclaim.
* Tied triggers if the affected unit moves more than 1 meter by any means.
* Voluntary movement triggers Tied.
* Forced movement triggers Tied.
* Push, Pull, Throw, Reclaim, Transplant, and Grapple-related movement can all trigger Tied if they move the unit more than 1 meter.
* Standing up from Prone does not count as movement for Tied.
* Tied resolves once.
* Tied is removed when its pending Reclaim resolves or is cancelled.
* If Mabel is Disabled or Eliminated before resolution, Tied ends without Reclaim.

---

## Reclaim Rules

Reclaim is Mabel’s thematic version of [[Snap|Combat Systems]].

* Reclaim moves the target in a straight line toward the Anchor Garden Bed.
* Reclaim is not teleportation.
* Reclaim obeys collision rules.
* Reclaim can collide with walls, hazards, and units.
* Reclaim triggers Impact Damage normally if it collides before reaching the Anchor Garden Bed.
* Reclaim knocks the target Prone if it reaches the Anchor Garden Bed.
* Reclaim breaks Grapple if it moves the reclaimed target.
* Reclaim does not damage or remove the Anchor Garden Bed.
* Reclaim resolves at the start of Mabel’s next turn.
* Reclaim does not cost Mabel AP.

---

## Notable Interaction Example: Mabel + Barnaby Bear

1. Mabel uses Hold the Row on an enemy.
2. There is no Garden Bed near the enemy, so Mabel places one at the enemy’s position.
3. Barnaby Bear uses Bear Hug on that enemy.
4. Barnaby’s throw moves the enemy more than 1 meter, triggering Tied.
5. At the start of Mabel’s next turn, the enemy Reclaims to the Anchor Garden Bed.
6. If Barnaby is still near the Anchor Garden Bed, the Reclaim may collide with him.
7. Normal Impact Damage and Prone rules apply to both units.

This is intentionally chaotic. It creates deliberate positioning combos, but it can also create accidental friendly collisions. That is acceptable for now and can be tuned during playtesting.

---

## Lore

After her husband fell into a coma, Mabel began gardening as a way to keep herself steady. For ten years, she found more companionship in her plants than in people. She talked to them, staked them, fed them, and kept their rows orderly. Her garden became the one place where she could still protect something.

Then her husband died, leaving behind unmanageable medical bills and a house full of silence.

When the Scientist found her, he did not pitch her a gladiator show. He pitched her a botany competition. He told her she could become closer to plants than any human had ever been. He told her the world could see how beautiful her garden could be.

She believed him.

The procedure fused her nervous system with growth nodes, seed pods, and creeping groundcover. Mabel can now root markers into the battlefield, pull allies to safety through the soil, and drag wandering enemies back to their row.

She still thinks she is gardening.

The arena is just a bed that has not been properly maintained yet.

---

## Announcer Quotes

* **On Selection:**  
  “She’s got dirt under her nails and a row for everybody! Give it up for Mabel!”

* **On Using Lay Groundcover:**  
  “Mabel’s planting something! Hope you like landscaping, folks!”

* **On Using Transplant:**  
  “Dig, move, replant! That’s how we do it in the garden!”

* **On Using Hold the Row:**  
  “Mabel says stay in your row! Do not wander, folks!”

* **On Elimination:**  
  “Mabel’s down! Looks like the garden needs a little rest!”

* **On Flatline:**  
  “And she’s been composted, folks! Rake it in!”

* **On Cybernetic Installation:**  
  “They’re bolting hardware onto the gardener! Hope that thing is weatherproof!”
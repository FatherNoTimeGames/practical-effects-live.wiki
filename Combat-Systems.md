[[Home]] > [[Combat Systems]]

# Combat Systems

Status: Active Brainstorm.
Related: [[Home]], [[Gameplay Core]], [[Design Principles]]

## Action Point (AP) Economy
The game uses a flexible Action Point pool rather than a strict "2 actions per turn" system.
* **Base AP:** Units generate **4 AP** at the start of their turn.
* **Movement Cost:** Moving costs **1 AP per 4 meters**. (A unit can spend all 4 AP to move 16 meters, or spend 2 AP to move 8 meters and save the rest for actions).
* **Action Costs:** Abilities, attacks, and interactions cost between 1 and 4 AP.
* **AP Banking:** Units can save unspent AP for their next turn, but the **Bank Cap is 2 AP**. (e.g., If you end your turn with 3 AP, 1 AP is lost, and you start next turn with 4 + 2 = 6 AP).

## Worldspace & Measurement
The game operates in a continuous 3D worldspace, not a strict grid. 
* **Measurement:** Distance is measured in Godot's native meters (1 Unit = 1 Meter). 
* **Push/Pull Math:** Displacement skills apply a set translation (e.g., "Pushes target 8 meters in the targeted direction").
* **Collision Raycasting:** When a unit is pushed/pulled, the engine calculates the path. If the unit collides with a wall, a hazard, or another unit before reaching the maximum distance, the movement stops immediately and triggers an **Impact**.

## Delayed Actions & Hidden Trajectories
Some abilities span multiple turns (e.g., Phase 1 on Turn A, Phase 2 on Turn B).
* **AP Deduction:** These abilities deduct AP upon activation, and deduct the remaining AP at the start of the execution turn.
* **Disabled Interruption:** If the initiating unit is disabled (Stunned/Incapacitated) before the execution turn, the action is cancelled and specific fallback effects occur (e.g., dropping a grappled target).
* **Hidden Landing Zones:** When a delayed displacement effect targets a location, that landing zone is hidden from the enemy team. Enemies may attempt to reposition during their intervening turns, but dodging the hidden zone is not guaranteed. If an enemy moves into the hidden landing zone before the throw resolves, they will be caught in the Impact.

## Core Status Effects
* **Stun:** The unit cannot take actions, move, or react. They completely lose their turn.
* **Prone:** The unit is knocked to the ground. They must spend **2 AP** at the start of their next turn to stand up. 
* **Grapple:** The target is immobilized. Attacks against them receive a large accuracy boost and increased critical chance. Usually lasts for 1 round or until broken.

## Impact Damage & Collisions
When a unit is Pushed, Pulled, or Thrown and collides with a solid object or another unit before their movement distance is exhausted, they suffer **Impact Damage**.
* **Hitting a Wall/Hazard:** Deals flat kinetic damage based on the distance they were pushed. Applies the [[Prone|Combat Systems]] status.
* **Hitting Another Unit:** Both the pushed unit and the unit they hit take Impact Damage. Both are knocked [[Prone|Combat Systems]].
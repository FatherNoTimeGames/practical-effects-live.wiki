[[Home]] > Design Principles

# Design Principles

Status: Active Brainstorm.
Related: [[Home]], [[Game Pillars]], [[Godot 4 Implementation]]

## Purpose
This page defines the non-negotiable rules and priorities that filter every design, technical, and narrative decision. If a feature idea conflicts with a principle on this page, it is either cut or redesigned until it aligns.

## 1. Code for Mod Support
All game data must be data-driven and decoupled from logic.
* **Technical implication:** Use [[Godot 4 Resource files|Godot 4 Implementation]] (`.tres`), JSON, or CSV for unit stats, abilities, dialogue, loot tables, and arena layouts. Avoid hardcoding values in GDScript.
* **Why:** A data-driven architecture allows players (and the developer) to add new characters, abilities, arenas, and balance patches easily. Adding a 31st character later should not require rewriting code.
* **Rule:** No gameplay-critical number should require recompiling the game to change.

## 2. Input Priority: Controller / Steam Deck First, Mobile Second, PC Third
The game is designed and tested for handheld console input first.
* **Controller / Steam Deck:** All UI, menus, combat targeting, and camera controls must be fully navigable with a gamepad. This is the primary development and QA target.
* **Mobile:** Touch controls and simplified UI scaling are the secondary target. Turn-based gameplay translates well to mobile.
* **PC (Mouse + Keyboard):** Supported, but not the primary design constraint.
* **Why:** The 3rd-person tactical view and "lean back" pacing align naturally with couch/handheld play.

## 3. Narrative Supports Systems, Systems Support Narrative
Every mechanical system must have a narrative justification, and every narrative beat must reinforce a mechanical truth.
* **Example:** The "Going Home" lie defined in the [[Narrative Premise]] is the mechanical trigger for elimination zones, loot drops, and the injury table. 
* **Rule:** If a mechanic exists without a narrative reason, it gets a narrative reason or it gets cut.

## 4. Symmetry Between Player and Enemy
As much as mechanically possible, the player's squad and the enemy AI squads share the exact same rules, mechanics, and limitations.
* **Example:** The [[Rule of 5|Gameplay Core]] death mechanic applies equally to player units and enemy units. 
* **Why:** Asymmetry in tactical games often feels cheap or artificial. True symmetry makes victories feel earned and losses feel fair.

## 5. Gear is Vertical, Cybernetics are Lateral
Loot and gear provide vertical power progression (making units objectively stronger and more lethal). Cybernetic replacements are lateral side-grades.
* **Why:** Vertical loot provides the dopamine hit of rogue-lite progression. Lateral cybernetics ensure that losing a limb feels like a desperate recovery rather than a min-max opportunity.

## 6. Scope Discipline
The game is defined by its constraints. 
* **Target Roster:** 25 to 30 unique characters at launch (see [[Cast & Roster]]). 
* **Squad Size:** 5 units per team.
* **Rule:** A tight, polished, deeply synergistic roster will always outperform a bloated one. Every additional mechanic must justify its existence.
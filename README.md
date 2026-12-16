# Continuation

A tiny, dependency-free 2D pixel-art night-shift prototype.

## Run it

Open `index.html` in a modern browser. Use **WASD** or the **arrow keys** to move, and hold **Shift** while moving to run. Stamina drains while running and recovers whenever you stop running. Press **E** to interact with doors or pick up nearby items, and **Q** to drop the selected item nearby so it can be picked up again with **E**. Press **1**, **2**, **3**, or **4** to change the selected inventory slot. Select the pistol and **click** to fire toward the pointer; selecting its slot again unequips it. Press **H** to test player damage.

## Health and combat

The pistol is on the backroom shelf next to the flashlight. Its single-shot hitscan has a short cooldown, stops at furniture, and damages the first customer along its path. Injured customers show a health bar; customers who reach zero health leave the active queue and are not checked out. The player's health is shown in the HUD; the **H** test key deals 10 damage, and a depleted health bar opens the game-over panel with a **Restart Day** option. Firing is disabled while computer, ID-card, or dialogue overlays are active.

The pistol uses [Single Pistol Gunshot 3.3](https://freesound.org/people/morganpurkis/sounds/392229/) by morganpurkis, licensed [CC0](https://creativecommons.org/publicdomain/zero/1.0/).

After the final customer exits, the post-shift sequence stages a synthesized generator failure, blackout, emergency-switch sound, and exact entity-count warning before starting the 60-second preparation timer. Red emergency lighting stays active through preparation, with a continuous wavering alarm and ticking that accelerates against the remaining countdown. The warning alarm, countdown alarm, ticking, generator and switch sounds, and distorted, layered entity screams are separate Web Audio effects. The in-game Audio panel independently controls music, entity screams, countdown alarm, ticking, and dialogue levels. The close arrival scream is gain-staged against the pistol sound and ducks the BGM while it plays. No recorded entity-scream asset is included; the current feral vocal is procedurally synthesized from layered sub-bass, distorted growls, a high shriek, and filtered noise. For a genuinely performed vocal texture, supply an original licensed `assets/audio/entity-feral-scream.wav`. The original 40-second battle score uses seven synchronized layers in `assets/audio/`: a heavy bass foundation, distorted guitar-like dark chords, alto harmony, a sustained synth bed, gritty texture, rhythmic pressure pulses, and a high tone that rises only near the loop's end. Entity calls occur occasionally during preparation and become a loud, close arrival scream at the encounter; the chord and harmony layers build over battle time and intensify as the entity closes in, attacks, or damages a barricade. All layers fade out when the encounter ends. The Pages workflow deploys every music layer.

## Ordering and restocking

Use **E** at the computer on the store counter to open the product order screen. Ordered products wait at the backroom delivery crate; interact there to pick up as many as 10 units directly into the cardboard-box shown in inventory slot 4. Press **4** to equip the box and see it in the player's hand. The item bar remains four slots wide. If an order is larger than your box or available shelf space, the remaining units stay at the delivery crate. Restock a matching shelf before picking up another product. Shelf stock, pending deliveries, carried stock, and the $200 starting balance are tracked separately.

## Customers and ID checks

Customers enter one at a time, browse and take available products from the shelves, then wait at the counter. Press **E** near a waiting customer to inspect their presented ID card. At the counter computer, choose **Verify ID**, manually enter the six-digit number from the card, and look up the record. A matching record enables several customer-specific questions and responses; choose **Complete checkout** when finished. The computer's **Order stock** tab remains available.

## Current prototype

- A cozy, top-down convenience store with stocked aisles, a cooler, a checkout counter, and a backroom.
- Separate street frontage and back alley scenes, with the employee door leading to the rear of the store.
- A larger custom pixel character, directional movement, walk animation, and furniture collisions.
- Physical pixel-art products, a backroom ordering terminal, deliveries, and manual shelf restocking.
- Three test customer profiles with shelf browsing, checkout IDs, verification records, and dialogue.

# flak-night-test

Flak night: a browser game about the gunner of an air-defence vehicle. Open `index.html` in a browser (it needs
`three.min.js` and `sounds.js` next to it). No build step.

## Skirmish

Waves of drones, jets and missiles over the city or the dam. Upgrades between waves can be switched on in the menu: kills
earn points, and after each wave you may buy one of three offers.

## Two vehicles
Pick one in the menu (skirmish; the campaign is played with the anti-aircraft vehicle).

- **AA vehicle**: the radar-guided anti-aircraft gun the game started with.
- **Tank**: a 1990s main battle tank with a 120 mm gun (sabot and multi-purpose rounds, loaded by hand), a coaxial machine gun, a laser
  rangefinder and its own gunner's sight. Its waves are enemy tanks, infantry fighting vehicles and rocket trucks, plus a few helicopters
  and drones for the second gun and the SAM site. `Z` switches the weapon, `X` the ammunition, `I` drives and halts.

## Sounds

The guns are real recordings with added low end (`sounds.js`); everything else is synthesised while the game runs. If
`sounds.js` is missing, the guns fall back to synthesised sounds.

The recordings come from US military video, which is in the public domain, and were cut and released on Freesound by
qubodup under CC0 (free for any use, no credit required). Freesound numbers:

| Used for | Recording |
| --- | --- |
| 120 mm tank gun, 57 mm | XM360 120 mm gun 67524, 67526; howitzer 67505, 67507, 67509, 67513, 67515 |
| Quad 23, revolver 35, twin 35, enemy autocannon | M242 25 mm chain gun 67579, 67580, 67581 |
| Gatling | GAU-12 25 mm 67558 |
| Coaxial machine gun | M240 67564, 67565, 67566, 67568, 67569 |

## Driving

`I` (or the DRIVE button) starts the engine. WASD or the left stick then drives the vehicle; the mouse, the arrow keys or
dragging the picture still aim the turret. SET UP (`I` again) stops and levels the vehicle and gives WASD back to the turret.

## Campaign: The long night

Five story missions, each on its own map. Winning one opens the next. A mission gives one star for the win and one for
each of two secondary objectives. Progress is saved in the browser.

| | Mission | Map | Structure |
|---|---|---|---|
| 1 | Last ferry | `#port` harbour, dusk | Evacuation: guard three ferries while they load and sail |
| 2 | The high road | `#pass` snowy mountain pass, dawn | Escort: seven trucks, two rockfall halts |
| 3 | Blind eye | `#desert` oil field, midday | Ambush: limited ammunition, identify before firing |
| 4 | Cold station | `#arctic` polar night | Blackout: no radar, displace under glide bombs until the array is on line |
| 5 | Daybreak | `#capital` three bridges, night to dawn | Three stages: saturation raid, boss, last salvo |

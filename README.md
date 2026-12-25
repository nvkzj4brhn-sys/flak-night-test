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

The sounds are modelled on German army equipment. Wherever a free recording of the real thing exists, it is used; the rest is
built from the closest recording. They live in `sounds.js`; electronic tones, sub-bass and the turbo whistle are synthesised
while the game runs. If `sounds.js` is missing, everything falls back to synthesised sounds.

**Recordings of the real equipment**

| Used for | Recording | Licence |
| --- | --- | --- |
| Tank engine (idle, middle speeds), tracks | Leopard 2A4, by Joni Heinonen: Freesound [161897](https://freesound.org/s/161897/), [161882](https://freesound.org/s/161882/), [161894](https://freesound.org/s/161894/) | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/); cut, pitch-levelled, looped, filtered |
| 120 mm gun, near and far; engine at full speed | Leopard 2 of the Danish army at Grafenwoehr, [DVIDS 348914](https://www.dvidshub.net/video/348914/), by Markus Rauchenberger | public domain |
| Twin 35, revolver 35 | Gepard of the Romanian army, [DVIDS 920606](https://www.dvidshub.net/video/920606/), by Maj. Alexanderl Watkins | public domain |
| Coaxial machine gun | Machine gun fired by Jägerbataillon 1, [DVIDS 921791](https://www.dvidshub.net/video/921791/), by Eugen Warkentin; played at the 1200 rounds/min of the MG3 | public domain |
| AA vehicle engine idle, tracks | Marder of Panzergrenadierbataillon 122, [DVIDS 510815](https://www.dvidshub.net/video/510815/), by Christoph Koppers | public domain |

No free recording of the MANTIS, Skyranger or Puma was found. The revolver 35 (the MANTIS and Skyranger 35 class) is built from the
Gepard's 35 mm rounds at 1000 rounds/min. Enemy autocannons use a 30 mm gun that fires the same 30 x 173 mm round as the Puma
and the Skyranger 30.

The appearance of U.S. Department of Defense (DoD) visual information does not imply or constitute DoD endorsement.

**Other recordings** (Freesound numbers, all CC0)

| Used for | Recording |
| --- | --- |
| Added punch in the 120 mm and the 57 mm | XM360 120 mm 67524, 67526; howitzer 67505, 67507, 67509, 67513, 67515 (qubodup) |
| Quad 23, added body in the 35 mm guns | M242 25 mm 67579, 67580, 67581 (qubodup) |
| Gatling; enemy 30 mm | GAU-12 67558; Mk 46 162258, 162259 (qubodup) |
| Explosions, airbursts | 189778, 182430, 162265, 67469, 67470, 67472, 67474 (qubodup); far away: 320788 (Kostrava) |
| Missile and rocket launches | 182794, 184274, 162368, 67544 (qubodup) |
| Turret drives | artillery piece being laid 171657 (qubodup); hydraulic pump 221925 (peridactyloptrix) |
| Armour hits, ricochets, passing shells | 625599 (alexanderdanner), 489918, 489920, 489924 (falcospizaetus), 522510 (FilmmakersManual), 507469 (Danjocross), 369962 (eneibol), 386113 (ldezem), 148840 (cedarstudios), 486035 (craigsmith) |
| Breech, doors, ammunition, cases | 407323 (kyles), 469630 (Fabrizio84), 586544 (DanielPickens), 522391, 522294, 522424 (FilmmakersManual) |
| Aircraft | jets 205581, 189446, helicopter 187681 (qubodup); quadcopter 329524 (LudwigMueller); propeller 403316 (straget); two-stroke drones 390742 (FunWithSound) |
| Wind, rain | 197232 (felix.blume), 595879 (chris5s) |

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

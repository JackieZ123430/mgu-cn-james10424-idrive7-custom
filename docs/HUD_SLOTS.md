# The G20 HUD: slots, BMW's guidance, and the guidance data

Findings from the user's 2020 M340i (G20, iDrive 7), so Custom HUD can show next to BMW's route guidance. Slot
numbers are the KOMBI's DCSM slots as cluster-render logs them (`dcsm: slot <slot> status <s> content <c> class <k>
map <m>`).

## Which slot our HUD can use (Nov 29 2026)

Tested with `tools/hud_side_probe.js` and `tools/hud_side_probe.conf` (cluster-render's `map` target pointed at the
slot, a test pattern drawn on it), parked, with BMW's route guidance running.

| Slot | What BMW uses it for | Our picture | BMW's guidance (slot 0x300) |
|---|---|---|---|
| 0x323 | the HUD map (what Custom HUD uses) | shows | **hidden**: 0x300 to 0x302 go to status 0 while ours is mapped |
| 0x322 | lists (media, playlists, recent calls) | shows | **hidden**, the same way |
| 0x321 | pop-ups (calls, apps' HUD pop-ups) | shows | **shows, compact** (below) |
| 0x330 | (BMW's HUD guidance on a G05) | never shown: `slot locked` | unaffected |
| 0x331 / 0x332 | | never shown: `slot in use (holder stock)` | unaffected |

The visible window is the same in each slot that showed (only the scene's middle: the probe's corner squares and
frame were cropped), but in 0x321 the picture sits further left than in 0x322 and 0x323.

## BMW's guidance: two contents in one slot

BMW's HUD guidance always lives in slot 0x300 as two contents mapped together, and the KOMBI chooses which one shows
by its map state (1 shown, 3 mapped behind):

| | 0x1000210 (full guidance) | 0x1000211 (class 1024, compact) | 0x301, 0x302 |
|---|---|---|---|
| Nothing of ours on the HUD | map 1, shown | map 3 | status 1 |
| Ours in 0x321 | map 3 | map 1, shown | status 0 |
| Ours in 0x322 or 0x323 | slot 0x300 status 0 | slot 0x300 status 0 | status 0 |

So there is no separate "compact slot": the compact arrow and distance are BMW's own content, which the KOMBI shows
in place of the full one while 0x321 is taken (it went back to full within 30 ms of the probe exiting). Taking 0x300
itself would hide BMW's guidance.

Two of our programs connected at once (a probe that ignored Ctrl-C, then a second run) put two Mikus on the HUD: both
were layers in our own scene in 0x323, not a second slot.

## Using 0x321 (not built)

- Ours and BMW's compact guidance together (photos, Nov 29 2026).
- 0x321 is BMW's call pop-up slot: Custom HUD there must give way to calls; how the KOMBI hands it over is untested.
- cluster-render's `hud` target takes slot 0x323 only (another `hud_slot` leaves the HUD out), so it needs the `map`
  target pointed at 0x321 (the Waze-on-cluster target) or a cluster-render change.
- Miku's place would need moving: the picture sits further left in 0x321.

## Guidance as data (BMW's catalog, `de.bmw.infotainment.navigation.guiding.Guidance`, instance `Main_Instance`)

To draw guidance ourselves in 0x323. From the catalog (`bmw_sdk/someip-interfaces.json`); what the car fills in is
not checked yet (a logging build on a guided drive would show it, after the manifest check on the car).

- `nextIntersection`: the next turn's distance as BMW formats it (`distance` text, `unit` FEET, KM, METER,
  MILE_UK, MILE_US, YARD, NONE, `rawDistance`), a description (text pieces, spacers, BMW icon handles), service
  icons.
- `conclusiveDart`: the next manoeuvre, `maneuver` one of
  - `intersection`: `direction` (STRAIGHT_ON, SLIGHT_LEFT/RIGHT, LEFT/RIGHT, HARD_LEFT/RIGHT, UTURN_LEFT/RIGHT,
    NONE) and `detailedGeometry` (31 values: EXIT_LEFT/RIGHT_TAKE_LEFT/RIGHT, TWO_WAY_FORK_TAKE_LEFT/RIGHT,
    THREE_WAY_FORK_TAKE_LEFT/CENTER/RIGHT and their overpass and underpass variants);
  - `branch`: BRANCH_LEFT/RIGHT, FORK_LEFT/RIGHT, HIGHWAY_IN_LEFT/RIGHT/STRAIGHT, HIGHWAY_OUT_LEFT/RIGHT/STRAIGHT,
    TRIPLE_FORK_LEFT/RIGHT/STRAIGHT, OVERPASS, UNDERPASS;
  - `roundabout`: exit number, exit angle, drive direction (LEFT, RIGHT);
  - `destinationManeuver`: position (LEFT, RIGHT, CENTER, NOT_DIGITIZED), chequered flag, stop-over number;
  - `laneChange`, `tollgate`, `tunnel`, `border`, `vehicleTransportation` (FERRY, CAR_TRAIN), `speedCamera`,
    `speedSectionCamera`, `dangerousCurve`, `schoolZone`, `trafficEvent` (delay), `trafficFlowItem`,
    `alongMainRoad`, `passiveManeuver`, `pointOfInterest`;

  plus `bargraphProgress` (the countdown to the turn) and `directionAbsolute`.
- `currentLaneGuiding`: rows of lanes, each with the direction to follow, its other directions, highlighted or
  not, extra info (BUS, HOV, BIKE, SCOOTER, TOLL_CASH, TOLL_ETC, TOLL_ETC_CASH, BLOCKED, ELLIPSIS); lane markers
  (DASHED, SOLID); the recommended lane and the car's lane.
- `currentRoad`: the current road as a description (text).
- Already read by the apps: `guidanceState`, `finalDestinationInfo`, `travelledDistance` (Sport's route bar).

BMW's junction map near a turn is not available as data: the catalog has only its on/off settings
(`junction3dViewEnabled`, `junction3dViewInKombiEnabled`); `GuidanceRenderedContent` exists but its event carries
nothing readable in the catalog.

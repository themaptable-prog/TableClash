# TableClash v0.06
39 local two-player games, including CPU opponents. Upload the contents of this folder to GitHub Pages. The standalone HTML edition can also be opened locally. The hosted edition uses a service worker for offline caching after its first successful load.

## Changes
- Path Finder: fixed orthogonal route; three nearly identical candidate grids, exactly one permitting the entire route. Difficulty increases grid size from 4×4 to 7×7.
- Colour Sequence: 2×2 easy/beginner, 2×3 medium, 3×3 hard. Mixed chooses a grid size per match. Each round appends one colour; longest completed chain wins. Selections are hidden until both finish or time expires. A failed player is eliminated while the other can extend their chain. Quick/standard/extended caps are 11/20/32 rounds.
- Conveyor Chaos: timed alternating increases, first object frequency at 5 seconds, then belt speed at 11 seconds, then frequency at 18 seconds, and so on. Each interval is one second longer. Previous 3% spawn interval reduction and 3.5% speed increase retained, with existing bounds. Progression uses active simulation time.
- Fishing Duel: pull back to cast; short repeated pulls towards your own end to reel in. Visible fish travel toward the casting point; excessive tension or slack loses the fish. Embedded SVG fish artwork, no external files.
- Shape Race: fewer, smoother CPU drawing points; modest score penalty; hard CPU has a 1-in-100,000 chance of a perfect score per drawing. Normal CPU scores capped below displayed perfection.
- Magnet Mayhem: drag magnet with one finger, use another on left attract pad (drag toward yourself) or right repel pad (drag away). Holding activates half strength; drag adjusts strength. Both pads may be held; their forces cancel proportionally. Stronger field and faster tracking. Experimental controls.
- Bomb Pass: direct forward flick, no reverse pull.
- Tug of War: full stamina lights the ring green and grants a full-quality pull.

Existing game IDs and settings retained. Automated Node simulation with a mock Canvas context: all 39 games at each CPU level, 4,000 Path Finder questions checked for exactly one valid grid. This is not physical touchscreen or browser visual testing. CPU balance, magnetic controls and fishing gesture feel need playtesting.

 v0.05: Conveyor Chaos schedule updated; other game mechanics unchanged.

## v0.06 — controls and physics
- Magnet Mayhem: each seat selects one of six field-pad mappings at the ready screen and can try the field before starting. Selection persists; preview physics does not affect the actual match. Modes: separate pads both up, both down, attract down/repel up, attract up/repel down; or both pads down-attract/up-repel, or the reverse.
- Shared drag objects follow touch targets at finite speed (typically 620–1050 game units/second); freehand drawings and discrete selections are not subject to this limit. Conveyor releases animate to their destination before scoring.
- Sling Pucks and Archer Duel: longer but still short aim dots. Archer moves sideways and transitions to aiming when pulled toward the player; releasing an aimed gesture fires. Curling and Castle Siege show a short aim marker and active turn instructions. Penalty Shootout: keeper slightly smaller, default aiming remains hidden.
- Obstacle Race: SVG cars; same starting traffic interval (.62 s), belt/road speed (78 units/s), and alternating progression as Conveyor Chaos. Identical obstacles per seat. Timed scoring replaces the former course-finish rule.
- Tank and Space Duel: tiled obstacles with three cells removed per projectile impact (or remaining cells if fewer); tank walls are stationary; asteroids drift, are nudged by impacts, and combine when their tiles touch.
- Tennis Rally: free movement in own court, finite racket speed and brief flick extension; simulated height, bounce rules and shared right-edge height indicators. Default rules require one bounce on receiving side before a return. A second bounce or going out after a valid bounce scores for the hitter; going out without a valid bounce scores for the receiver.
- Basketball Duel: touch displays ball, forward flick releases, white backboard rebounds shots, outlined hoop, side height indicators and dual instructions. Scoring uses a simplified descent window, not full 3D physics.
- Fullscreen requests are attempted during user gestures whenever not already fullscreen; browser/platform restrictions apply.

Validation: JS syntax, 117 mock-canvas CPU simulations (39 games × 3 levels), Chromium injected-content checks of game menu, six magnet modes, independent mode persistence, preview/ready/start, and Obstacle Race rendering. Local-file browser navigation was blocked by environment policy, so injected content was used. Real touch, fullscreen on target devices, hosted offline caching, and physics balancing still need playtesting.

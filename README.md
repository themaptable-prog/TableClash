# TableClash v0.04
39 local two-player games, including CPU opponents. Upload the contents of this folder to GitHub Pages. The standalone HTML edition can also be opened locally. The hosted edition uses a service worker for offline caching after its first successful load.

## Changes
- Path Finder: fixed orthogonal route; three nearly identical candidate grids, exactly one permitting the entire route. Difficulty increases grid size from 4×4 to 7×7.
- Colour Sequence: 2×2 easy/beginner, 2×3 medium, 3×3 hard. Mixed chooses a grid size per match. Each round appends one colour; longest completed chain wins. Selections are hidden until both finish or time expires. A failed player is eliminated while the other can extend their chain. Quick/standard/extended caps are 11/20/32 rounds.
- Conveyor Chaos: higher initial arrival rate, gradual belt acceleration and shorter spawn intervals every three arrivals per player, with upper/lower speed bounds.
- Fishing Duel: pull back to cast; short repeated pulls towards your own end to reel in. Visible fish travel toward the casting point; excessive tension or slack loses the fish. Embedded SVG fish artwork, no external files.
- Shape Race: fewer, smoother CPU drawing points; modest score penalty; hard CPU has a 1-in-100,000 chance of a perfect score per drawing. Normal CPU scores capped below displayed perfection.
- Magnet Mayhem: drag magnet with one finger, use another on left attract pad (drag toward yourself) or right repel pad (drag away). Holding activates half strength; drag adjusts strength. Both pads may be held; their forces cancel proportionally. Stronger field and faster tracking. Experimental controls.
- Bomb Pass: direct forward flick, no reverse pull.
- Tug of War: full stamina lights the ring green and grants a full-quality pull.

Existing game IDs and settings retained. Automated Node simulation with a mock Canvas context: all 39 games at each CPU level, 4,000 Path Finder questions checked for exactly one valid grid. This is not physical touchscreen or browser visual testing. CPU balance, magnetic controls and fishing gesture feel need playtesting.

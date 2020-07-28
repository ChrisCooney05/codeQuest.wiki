Grid Size: 55x55px

Game Rows: 13

Game Columns: 14

***
* No. || Use || Collision || Colour
* 0 |  Open Space  |  None  |  White
* 1 |  Floor  |  Top Collision  |  Brown
* 2 |  Obstacle  |  Collision on all sides  |  Green
* 3 |  Platform  |  Top Collision  |  Blue
* 4 |  Left wall  |  Right Collision  |  Purple
* 5 |  Right wall  |  Left Collision  |  Red
* 6 |  Winning Tile  |  None  |  Yellow
***


Every Level Must Have:
* a line of 1's at the very bottom to represent the floor (can have gaps as a hole that the player must avoid)
* a line of 4's along the left side above the floor to represent the left wall
* a line of 5's along the right side above the floor to represent the right wall
* a single 6 to signify the location of the winning tile

Note:
* having left/right walls sounds pointless but it actually helps with collision detection
* falling through a "hole" resets the players position to the start
* avoid having the player walk/fall through a 1 grid space (its very temperamental so the player may get stuck)
* avoid "falling off" an obstacle/platform, ideally the player should always jump on or off
* the player may get stuck in a tile that is just to the left of a left corner - play it by ear, it may or may not be an issue
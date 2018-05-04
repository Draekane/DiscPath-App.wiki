# DiscPath Flight Visualizer / Bag Mapper
Welcome to DiscPath, an idea borrowed and expanded on.  The intent is to have an online form that allows users to map their bag to see where they might have deficiencies, gaps, or overlaps.  Do they need a little more understable in their bag, or a little more overstable?  How will power and speed affect them?

A big thanks to:
* the original [discpath](http://discpath.haxor.fi/) for the mapping logic.
* [Inbound Disc Golf InFlight Guide](http://www.inboundsdiscgolf.com/) for all the great flight information.

## Current Features
* Add any disc available at Inbound Disc Golf to your bag and view the flight path
* Enable or disable discs in your bags or whole groups of discs by type (Distance Driver, Fairway Driver, Midranges, or Putt & Approach).
* Set a wear value on your discs to adjust their flight patterns by how beat-in they are (1-10)
* Set Throwing style of Right Hand Backhand / Left hand Forehand or Left Hand Backhand / Right Hand Forehand to affect the flight path of the discs.
* Set the power (vs. the disc's speed rating) of the throw to affect the flight path of the discs.
* Change display options on the flight map
  * Spread - Show or hide the disc spread, based on throwing the disc at different powers, where it would most likely land.
  * Paths Per Disc - Adjust how many paths are drawn for each disc.  If All are shown, the highlighted path represents the current power value.
  * Labels - Show or Hide the Disc Name and Range labels applied to the landing points.
  * Circle (10m/15m) - Show or hide the colored outline of 10m radius from possible landing and 15m radius from possible landing.
* Export your settings to a JSON file of your bag to save one or multiple possible bags for later analysis.
* Import saved bags in the same JSON file format to reload a previously exported bag for continued analysis.

## Future Features
* Multiple Bags - The ability to create in memory, export, and import multiple bags, allowing you to make up more than one setup (a Windy day setup, forest setup, etc...), and switch between them easily.
* Custom Disc Notes - Allowing at least minimal disc notes so that a user can add if a certain disc has a specific stamp or color, etc... to make them easier to identify.
* Weight Adjustment - The ability to set a given weight (or at least rough range) for a disc to affect the flight path of the disc (so you can see how that air plastic might fly vs. a max weight of the same mold).
* Wind Adjustments - The ability to set a wind direction and speed and see how that affects the flight path of the disc (if you are playing in a head wind, vs. a tail wind, vs. a side wind...).

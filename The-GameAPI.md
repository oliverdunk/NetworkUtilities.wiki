# Explaining the GameAPI
**NetworkUtilities ** has a great, build in framework for the development of reliable, fast and modern games. This include automatic logging to Hastebin, debugging and custom events for ease of use.

# Beginning our development
All games require a custom class, which extends Game. You'll notice how your IDE automatically implements the **getName()**, **getRawName()**, **getAllStates()** and **getLobbyLocation()** methods. These are required by NetworkUtilities to run a game smoothly.

What are they?
- **getName()** - The name displayed to users using commands to display a game's name
- **getRawName()** - This name is used for debugging and in output log files
- **getAllStates()** - returns a list of GameState extending classes (we'll explain this more later)
- **getLobbyLocation()** - quite literally, returns the location for the games lobby. _null _is supported too.
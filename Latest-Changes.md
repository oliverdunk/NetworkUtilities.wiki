# 1.3-RELEASE

**Changes and Additions**
* Added support for Travis CI server for build status
* Now works with 1.7 Java, by downgrading the used libraries in CommandManager
* Inventory GUI API, for creating simple interfaces for users
* CommandManager command argument renamed to label to follow Bukkit conventions

**Bug Fixes**
* CommandManager no longer tries to alter a fixed size ArrayList
* Added a system for checking if a player is in a team in the TeamExtension class
* Fixed pom.xml so that it actually builds
* Removed junk, and deprecated methods


# 1.3-SNAPSHOT

**Changes and Additions**
* Code updated to follow Google's Java Style
* EventAPI removed
* RawNames and Names in GameState, Game, and GameExtension instances are now taken in the constructor rather than as an abstract method.
* Boolean replaced with boolean in all cases - Boolean was always unintentional.
* killPlayer() method added to the Game class to allow a players death to be handled correctly when forced.
* ListUtils now deprecated as Java 8 adds some great alternatives that renders it obsolete.
* Added WARNING preset to Message format defaults.
* GamePlayer now has a hasData method to check if the player has stored data.
* Included examples updated to follow new conventions.

**Bug Fixes**
* Spectator Mode players are now teleported back to spawn upon death in the void.
* GamePlayer reset method now resets EXP.

# 1.3-SNAPSHOT (MERGED WITH MASTER FOR BUG FIXES)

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

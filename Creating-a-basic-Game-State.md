In your game class, include the following:

	List<GameState> states = new ArrayList<GameState>(); //Array of game states
	
	@Override
	public List<GameState> getAllStates() {
		return states; //Return the game states
	}

This creates a list, which will contain all of your GameState instances, as well as a method which NetworkUtilities can use to get them. 

Create a new class (we'll call it 'PreGameState.class'), and implement it using the following line under the super constructor in the constructor of your class.

		states.add(new PreGameState(this));

While you could add it in the getAllStates() method, this would cause memory leaks due to a large number of class creations on the method call. You only want to make each state once (you can add reset methods to states if you need to reset them after a game).

Now let's get in to the game state class. Use the following constructor:

	public PreGameState(Game game) {
		super(game, "name", ChatColor.GREEN + "DisplayName");
	}

The first argument is passed in through the constructor, and is an instance of your current game. The second is the internal name, used for logging, and the final argument a display name to be used in chat messages.

	@Override
	public boolean onStateBegin() {
		return true;
	}

	@Override
	public boolean onStateEnd() {
		return true;
	}

Generally, you should always return true in these methods. Returning false in onStateBegin() stops a game entering the state, and returning false in onStateEnd() prevents the state from being left.

	@Override
	public void tick() {
				
	}

These are the default methods for a game state. onStateBegin() fires when the state starts, and onStateEnd() fires when it switches to the next state. The tick() method runs once per second.

You can also dynamically register and unregister listeners anywhere within your GameState class.

	@Override
	public boolean onStateBegin() {
		registerListener(this);
		return true;
	}

	@Override
	public boolean onStateEnd() {
		unregisterListener(this);
		return true;
	}

This makes it possible to add event handlers to your state. For example, you could include the following in your lobby state - make sure your class implements listener too, or Bukkit cannot handle it.

	@EventHandler
	public void onFood(FoodLevelChangeEvent e){
		e.setCancelled(true);
	}
	
	@EventHandler
	public void onDrop(PlayerDropItemEvent e){
		e.setCancelled(true);
	}
	
	@EventHandler
	public void onPickup(PlayerPickupItemEvent e){
		e.setCancelled(true);
	}
	
	@EventHandler
	public void onBlockBreak(BlockBreakEvent e){
		e.setCancelled(true);
	}
	
	@EventHandler
	public void onWeather(WeatherChangeEvent e){
		e.setCancelled(true);
	}
	
	@EventHandler
	public void onHit(EntityDamageEvent e){
		e.setCancelled(true);
	}

This prevents players from:
* Taking damage
* Dropping items
* Picking up items
* Breaking blocks

It also disables any change in the weather.

Finally, add whatever you need to in the tick() method. For something like a countdown, make an int in the class like so:

	private int lobbyTimer = 60;

Now in your tick() method, decrement the value:

		lobbyTimer--;

Calling 

	gameInstance.nextState();

will advance the game to the next game state in the array (You can do this in your tick() method when the lobbyTimer has reached a value of less than one - don't require it to equal to zero, as if an onStateStart() or onStateEnd() method returns false your method call will be ignored.

_If you want to request me to write something, feel free to message me, either here or on Twitter: @gmemstr_
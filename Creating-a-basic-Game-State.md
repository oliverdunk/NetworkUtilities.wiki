_Note: this tutorial assumes you have a basic knowledge of Spigot plugins & Java_

In your game class, make sure you have the following method

	List<GameState> states = new ArrayList<GameState>(); //Array of game states
	
	@Override
	public List<GameState> getAllStates() {
		return states; //Return the game states
	}

Create a new class, for this tutorial name it 'PreGameState.class', then add the following line to getAllStates()

		states.add(new PreGameState(this));

This will add the game state class to the array of game states.

	@Override
	public List<GameState> getAllStates() {
		states.add(new PreGameState(this);
		return states;
	}


Now let's get in to the game state class. Make sure you have the following in your class:


	public PreGameState(Game game, String name, String displayName) {
		super(game, name, displayName);
		// TODO Auto-generated constructor stub
	}

	@Override
	public boolean onStateBegin() {
		// TODO Auto-generated method stub
		return false;
	}

	@Override
	public boolean onStateEnd() {
		// TODO Auto-generated method stub
		return false;
	}

	@Override
	public void tick() {
		// TODO Auto-generated method stub
		
	}

These are the default methods for a game state. onStateBegin() fires when the state starts, and onStateEnd() fires when it switches to the next state. tick() runs every second.

Next, change public PreGameState() to this:

	public PreGameState(Game game){
		super(game, "PreGameState", "PreGameState");
	}

This names the state for debugging purposes (super).

Something I think is a good idea is to add this to your onStateBegin() and onStateEnd() methods:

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

This makes it possible to add event handlers to your state. Make sure your class implements Listener. Some basic things for a pre-game state ('lobby' state) are:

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

This makes sure that the player does not:
* Take damage
* Drop items
* Pick up items
* Break blocks

It also makes sure the weather in the lobby doesn't change.

And now, add whatever you need to in the tick() method. For something like a countdown, make an int at the start of the class like so:

	private int lobbyTimer = 60;

Then at the very beginning of tick() do:

		lobbyTimer--;

So 60 = 60 seconds. 

Calling 

	gameInstance.nextState();

will advance the game to the next game state in the array.

_If you want to request me to write something, feel free to message me, either here or on Twitter: @gmemstr_
	1. GameHome.js
		a. newGameClick 
		b. newGame(# of assets to create)
	2. GameController.cs
		a. Create assets
		c. NewGame(assets)
	3. MarketService.cs
		a. Creates a new economy
		b. Instantiates a new list of market metrics
		c. Adds the game company assets
		d. Creates a new market
		e. Adds the gameId to the assets
		g. Gets HAUS
		h. Adds HAUS to the game
		i. Updates the assets in the DB
		k. Adds the economy to the DB
		l. Returns the GameId
	4. GameHome.js
		a. Set gameId in client
		b. createPlayers

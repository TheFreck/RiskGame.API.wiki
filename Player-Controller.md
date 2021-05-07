	• Get
		○ [HttpGet]
			§ Task<ActionResult<List<Player>>> Get()
			§ Gets all players
			§ Returns list of all players
		○ [HttpGet("{id:length(36)}")]
			§ Task<ActionResult<Player>> Get(string id)
			§ Gets requested player
			§ Returns requested player
	• Post
		○ [HttpPost]
			§ ActionResult<PlayerIn> Create([FromBody]PlayerIn playerIn)
			§ Creates a new player
			§ Returns created player
		○ [HttpPost("add-shares/{playerId:length(36)}/{assetId}/{qty}")]
			§ Task<ActionResult<Player>> AddShares(string playerId, string assetId, int qty)
			§ Adds shares to the player
			§ Returns the player
	• Put
		○ [HttpPut("{id:length(36)}")]
			§ Task<ActionResult> Update(string id, [FromBody]PlayerIn playerIn)
			§ Updates a player with the given change set
			§ Returns void
		○ [HttpPut("clear-portfolio/{id:length(36)}")]
			§ Task<ActionResult<string>> ClearPortfolio(string id)
			§ Clears the player's portfolio
			§ Returns a message of completion
		○ [HttpPut("clear-cash/{id:length(36)}")]
			§ Task<ActionResult<string>> ClearCash(string id)
			§ Clears the player's wallet
			§ Returns a message of completion
	• Delete
		○ [HttpDelete("{id:length(36)}")]
			§ ActionResult Delete(string id)
			§ Deletes the given player
			§ Returns void;

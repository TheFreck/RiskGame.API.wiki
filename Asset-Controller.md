	• Get
		○ [HttpGet]
			§ Task<ActionResult<List<Asset>>> Get()
			§ Gets a list of all assets
			§ Returns list of all assets
		○ [HttpGet("{id:length(36)}")]
			§ Task<ActionResult<Asset>> Get(string id)
			§ Gets the specific asset given
			§ Returns asset
		○ [HttpGet("shares/{id:length(36)}")]
			§ Task<ActionResult<List<Share>>> GetShares(string id)
			§ Gets the shares of the given asset
			§ Returns shares
	• Post
		○ [HttpPost]
			§ ActionResult<AssetIn> Create([FromBody] AssetIn assetIn)
			§ Creates a new asset
			§ Creates new shares of asset
			§ Returns the asset
	• Put
		○ [HttpPut("{id:length(36)}")]
			§ Task<IActionResult> Update(string id, AssetIn assetIn)
			§ Updates the asset with the given change set
			§ Returns string or void
	• Delete
		○ [HttpDelete("{id:length(36)}")]
			§ Task<IActionResult> Delete(string id)
			§ Removes given asset from database
			§ Returns completion message

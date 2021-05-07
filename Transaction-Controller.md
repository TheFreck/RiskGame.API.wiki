	• Get
		○ [HttpGet]
			§ ActionResult<string> Get()
			§ Returns a message saying you are connected to the server
	• Post
		○ [HttpPost]
			§ Task<ActionResult<TradeTicket>> Trade(TradeTicket trade)
			§ Submits a trade
			§ Returns the trade ticket with a success message
	• Put
	• Delete

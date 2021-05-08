	1. TransactionController
		a. Trade
			i. Takes TradeClient
			ii. Returns TradeClient
		b. TransactionService.InsertTrade
	2. TransactionService
		a. InsertTrade
			i. Takes TransactionResource
		b. TransactionContext.AddTrade
	3. TransactionContext
		a. AddTrade
			i. Takes TransactionResource
			ii. Inserts transaction into MySQL db
                b. Returns void
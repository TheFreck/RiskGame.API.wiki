	• Mongo
		○ Stores
			§ Players
				□ ObjectId
					® String
					® Mongo id
				□ GameId
					® Guid
					® Foreign Key to the Economy collection
				□ PlayerId
					® Guid
					® Application Id for the Player
				□ Name
					® String
					® Human readable name
				□ Cash
					® Int
					® Player's cash balance
					® Perhaps move to MySQL
				□ RiskTolerance
					® Double
					® A ratio of assets to cash
					® A target that the player will approach through trading
					® If, down the road, this value changes then move to SQL
				□ Experience
					® Sophistication
						◊ Enum
							} Novice
							} Savvy
					® Determines how much information the player has access to
					® Think about allowing Novice AI players become Savvy over time
				□ ModelType
					® ModelTypes
						◊ Enum
							} Asset
							} Share
							} Player
							} Cash
					® Contains the model type
					® Used to convert models into ModelReferences
			§ Assets
				□ ObjectId
					® String
					® Mongo id
				□ GameId
					® Guid
					® Foreign Key to the Economy collection
				□ AssetId
					® Guid
					® Application Id for the Asset
				□ Name
					® String
					® Human readable name
				□ SharesOutstanding
					® Int
					® The number of shares of this asset available to be traded
					® Used in the creation of the asset and its shares
				□ TradeHistory
					® A list of Tuples<TradeType,double>
						◊ Buy or Sell
						◊ The price per share
				□ LastBuyPrice
					® Double
					® The last price that was paid for a share of this asset
				□ LastSellPrice
					® Double
					® The last price that was gotten for a share of this asset
				□ MostRecentValue
					® Double
					® The value of the CompanyAsset owned by this asset
				□ LastDividendPayout
					® Int
					® The total amount last paid to shareholders
				□ LastDividendDate
					® DateTime
					® How long ago the last dividend was paid
				□ Message
					® String
					® Used to pass errors if the db transaction was unsuccessful
				□ ModelType
					® ModelTypes
					® Contains the model type
					® Used to convert models into ModelReferences
				□ CompanyAsset
					® CompanyAsset
						◊ AssetId
							} Guid
							} A foreign key linking this to the Asset that owns it
						◊ PrimaryIndustry
							} IndustryTypes
								– Enum
									w Red
									w Orange
									w Yellow
									w Green
									w Blue
									w Violet
								– A growth rate is calculated for each industry
								– The actual growth wave is a combination of this and the secondaryIndustry
						◊ SecondaryIndustry
							} IndustryTypes
						◊ Value
							} Double
							} The current value of the company asset
						◊ Waves
							} A list of waves still affecting the growth
							} Waves are removed once they expire
							} Value
				□ Debt
					® Int
					® The Equity Multiplier
						◊ Debt / Equity
					® Multiplied by the value of the CompanyAsset to reach the total value of the Asset
				□ CompanyHistory
					® A list of Tuple<DateTime,double>
					® The time the value was measured
					® The CompanyAsset value at that time
			§ Shares
				□ ObjectId
					® String
					® Mongo id
				□ GameId
					® Guid
					® Foreign Key to the Economy collection
				□ ShareId
					® Guid
					® Application Id for the Share
				□ _assetId
					® Guid
					® Foreign key to the Asset this share represents
				□ Name
					® String
					® Human readable name
				□ History
					® A list of trade records
					® Buyer
						◊ ModelReference
					® Seller
						◊ ModelReference
					® ShareId
						◊ Guid
					® Price
						◊ Int
					® TradeTime
						◊ DateTime
				□ CurrentOwner
					® ModelReference
				□ DividendOutstanding
					® Int
					® The dividend that hasn't yet been paid to the shareholder
				□ ModelType
			§ Economies
				□ ObjectId
					® String
					® Mongo id
				□ GameId
					® Guid
					® Foreign Key to the Economy collection
				□ Assets
					® An array of CompanyAssets
					® Will convert this to a dictionary
					® The assets being traded
				□ Markets
					® A list of Tuple<DateTime,MarketMetrics>
					® The time of the market
					® The conditions of the market at the time
				□ isRunning
					® Boolean
					® Whether the game is looping
			§ Markets
				□ ObjectId
					® String
					® Mongo id
				□ GameId
					® Guid
					® Foreign Key to the Economy collection
				□ SequenceNumber
					® Int
					® The order in the sequence of markets in the economy
				□ Red
				□ Orange
				□ Yellow
				□ Green
				□ Blue
				□ Violet
					® Double
					® The growth rate of the industry
				□ RedDirection
				□ OrangeDirection
				□ YellowDirection
				□ GreenDirection
				□ BlueDirection
				□ VioletDirection
					® Direction
						◊ Up
						◊ Down
					® Whether the growth was positive or negative
				□ Assets
					® An array of CompanyAssets
					® Will convert to a dictionary
	• MySQL
		○ Stores
			§ Transactions
				□ GameId
					® Foreign key linking to the game
				□ Buyer
					® The Id of the buyer
				□ Seller
					® The Id of the seller
				□ Asset
					® The Id of the asset
				□ Shares
					® Number of shares traded
				□ Cash
					® The amount of cash exchanged
				□ TradeTime
					® The time the transaction occurred

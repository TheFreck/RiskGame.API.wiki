	• Game Home
		○ New game button
		○ Holds chart component
	• Chart Container
		○ Contains the chart component
		○ Fetches data from API
		○ Knows whether or not the chart is running
		○ Start stop button
	• Chart Loop
		○ Handles the game loop
		○ Re-renders when the game turns on or off as looping or inert
		○ Asks the chart container for data each round
		○ Finds high and low
		○ Cleans the data - move this to the pixel
			§ Converts data to % of high - low
				□ Move this to the pixel
	• Chart
		○ Is Re-rendered with each tick of the chart loop. 
		○ Holds the chart pixels in a visible space
	• Chart Pixel
		○ Displays a single OHLC 
		○ Pass in raw ohlc and high and low
		○ Convert ohlc to % of high - low

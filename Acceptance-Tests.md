# Use Cases

## Game Setup
#### Scenario 1
- **GIVEN:** Each Player gets 6,000$
- **AND:** Rest of the money is put into a pile
- **WHEN:** Each Player draws a tile 
- **AND:** Puts it face up on a matching letter space on a gameboard
- **AND:** A Player plays a card closest to 1A they play first
- **THEN:** All six players decide as a group whether the money and stocks acquired will be openly displayed

## Playing A Tile

## Buying Stocks

### UC01 - Purchasing Stock
#### Test 1 - Normal Case
- **GIVEN:** Player One has legally placed a tile
- **AND:** Resolved all activities involved with placing the tile
- **WHEN:** Player One requests 2 Stock in Tower
- **AND:** Correct payment is issued to the stock market tray
- **THEN:** Requested stock is issued to Player One
#### Test 2 - Insufficient Funds
- **GIVEN:** Player One has legally placed a tile
- **AND:** Resolved all activities involved with placing the tile
- **AND:** Has a current balance of $0
- **WHEN:** Player One requests 1 Stock in American
- **THEN:** An appropriate message is displayed, use case exit
#### Test 3 - Insufficient Stock
- **GIVEN:** Player One has legally placed a tile
- **AND:** Resolved all activities involved with placing the tile
- **WHEN:** Player One requests 3 Stock in Festival
- **AND:** All 25 Festival Stock have already been purchased
- **THEN:** Prompt player for different selection or exit

## Drawing a Tile

## Ending the Game

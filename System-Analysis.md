# System Analysis
## Use case tables:
### Starting the game
|     Current player    |      Next player      |                                 Responses from the system                                |
|:---------------------:|:---------------------:|:----------------------------------------------------------------------------------------:|
| 1) Load into the game | 1) Load into the game |                                                                                          |
|                       |                       | 2) Players gain a starting value of $6,000                                               |
| 3) Draw a tile        |                       |                                                                                          |
|                       | 4) Draw a tile        |                                                                                          |
|                       |                       | 5) Determine who plays first by the person who drew the lowest number-letter combination |
| 6) Draw 6 more tiles  |                       |                                                                                          |
|                       |                       | 7) Save the 6 cards in players 1 “hand”                                                  |
|                       | 8) Draw 6 more tiles  |                                                                                          |
|                       |                       | 9) Save the 6 cards in players 2 “hand”                                                  |
|                       |                       | 10) Player who drew the lowest number-letter combination starts the game                 |

### Places a tile and doesn't create a business
|  Current player  |    Next player   |                                Responses from the system                               |
|:----------------:|:----------------:|:--------------------------------------------------------------------------------------:|
| 1) Places a tile |                  |                                                                                        |
|                  |                  | 2) Area on the board becomes “occupied” by the tile and removes tile from players hand |
|                  |                  | 3) Gives current player a new random tile that’s not currently used or in a hand.      |
|                  | 4) Places a tile |                                                                                        |
|                  |                  | 5) Area on the board becomes “occupied” by the tile and removes tile from players hand |
|                  |                  | 6) Gives next player a new random tile that’s not currently used or in a hand.         |

### Player creates a business on their turn
|                                      Current player                                      |                                    Next player                                    |                                                                        Responses from the system                                                                                 |
|:----------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| 1) Places a tile and chooses to buy stock(s) from the available hotels (only 3 per turn) |                                                                                   |                                                                                                                                                                                  |
|                                                                                          |                                                                                   | 2) Deducts the total price of stocks from current player bank and gives them the stocks while deducting the total number of stocks available to purchase for the specific hotels |
| 3) Draws a new hotel card face down                                                      |                                                                                   |                                                                                                                                                                                  |
|                                                                                          | 4) Places a tile and chooses to buy stock(s) from the available (only 3 per turn) |                                                                                                                                                                                  |
|                                                                                          |                                                                                   | 5) Deducts the total price of stocks from next player bank and gives them the stocks while deducting the total number of stocks available to purchase for the specific hotels    |
|                                                                                          | 6) Draws a new hotel card face down                                               |                                                                                                                                                                                  |
| 7) Can’t place a tile but still decides to buy stock(s)                                  |                                                                                   |                                                                                                                                                                                  |
|                                                                                          |                                                                                   | 8) Deducts the total price of stocks from current player bank and gives them the stocks while deducting the total number of stocks available to purchase for the specific hotels |
|                                                                                          | 9) Can’t place a tile but still decides to buy stock(s)                           |                                                                                                                                                                                  |
|                                                                                          |                                                                                   | 10) Deducts the total price of stocks from next player bank and gives them the stocks while deducting the total number of stocks available to purchase for the specific hotels   |

### Places a tile but doesn't have money to buy a stock
|             Current player            |              Next player              |                                          Responses from the system                                          |
|:-------------------------------------:|:-------------------------------------:|:-----------------------------------------------------------------------------------------------------------:|
| 1) Must place a hotel tile if able to |                                       |                                                                                                             |
|                                       |                                       | 2) Informs the player they don’t have<br>  money to buy stock(s) and can’t trade<br>  stocks until a merger |
| 3) Draw a tile card face down         |                                       |                                                                                                             |
|                                       | 4) Must place a hotel tile if able to |                                                                                                             |
|                                       |                                       | 5) Informs the player they don’t have<br>  money to buy stock(s) and can’t trade<br>  stocks until a merger  |

### Places a tile and merges two or more businesses


### Places a tile between two permanent businesses

### Player buys a stock

### Player sells stock when a merge occurs

### Player keeps stock when a merge occurs

### Player exchanges stock when a merge occurs

## Use case Diagrams

## Acceptance Tests

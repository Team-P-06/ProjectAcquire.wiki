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
### Saving a current game
|             Current player             | Next player |                Responses from the system               |
|:--------------------------------------:|-------------|:------------------------------------------------------:|
| 1) Presses a save game   event handler |             |                                                        |
|                                        |             | 2) Save the current game state data to be loaded later |
|                                        |             | 3) Close the game                                      |
### Starting a saved game
|     Current player    |                     Next player                     |   Responses from the system   |
|:---------------------:|:---------------------------------------------------:|:-----------------------------:|
| 1) Start a saved game | 2) Loads into the saved game current player created |                               |
|                       |                                                     | 3) Saved game state is loaded |
### Places a tile and it becomes a dead tile
|                   Current player                   | Next player |        Responses from the system        |
|:--------------------------------------------------:|:-----------:|:---------------------------------------:|
| 1) Places a tile in between 2 permanent businesses |             |                                         |
|                                                    |             | 2) The current tile becomes a dead tile |

Definition of dead tile: a tile that doesn’t allow players to buy stocks or merge permanent businesses 
### Places a tile next to business with 10 tiles
|                          Current player                         | Next player |             Responses from the system            |
|:---------------------------------------------------------------:|-------------|:------------------------------------------------:|
| 1) Places a tile that would connect to a business with 10 tiles |             |                                                  |
|                                                                 |             | 2) The business will become a permanent business |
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
| Current player                                                                | Next player                                                                  | Responses from the system                                                                                                            |
|-------------------------------------------------------------------------------|------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| 1) Places a tile between two or more businesses                               |                                                                              |                                                                                                                                      |
|                                                                               |                                                                              | 2) Compare the number of tiles between the companies, the company with the most tiles absorbs the next smaller company.              |
|                                                                               |                                                                              | 3) Compare current players' number of stocks in the defunct business.                                                                |
|                                                                               |                                                                              | 4) Give the majority bonus to the player with the most stocks in the defunct company and add the money to the players total money.   |
|                                                                               |                                                                              | 5) Give the minority bonus to the player with the least stocks for the defunct company and add the money to the players total money. |
| 6) Player chooses to sell, keep, or exchange stocks from the defunct company. |                                                                              |                                                                                                                                      |
|                                                                               |                                                                              | 7) Player chooses to either buy, sell, or keep stocks                                                                                |
|                                                                               | 8) Player chooses to sell, keep, or exchange stocks from the defunct company |                                                                                                                                      |
|                                                                               |                                                                              | 9) Go to buy, sell, or keep stock use case.                                                                                          |
|                                                                               |                                                                              | 10) If there is another company to be absorbed, go to 2                                                                              |

**_Note: If the current player. Does not have enough money to buy ANY shares of ANY company, or 2. Chooses to stop buying stop after buying one or two shares, this use case should terminate. _**

### Places a tile between two permanent businesses
|                       Current player                      |                                    Responses from the system                                            |
|:---------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------:|
| 1) Places a tile between two or more permanent businesses |                                                                                                         |
|                                                           | 2) Informs the user that that is a dead space and allow them to redraw a tile to replace the dead tile. |
|                                                           | 3) Allow the player to place another tile.                                                              |

### Player buys a stock
|                             Current player                            |                       Responses from the system                               |
|:---------------------------------------------------------------------:|:-----------------------------------------------------------------------------:|
|                                                                       | Queries if Current player has enough money to buy any stock, If not, end.     |
| 1) Choose a business to buy stocks from and buy up to 3 total stocks. |                                                                               |
|                                                                       | 2) Calculate the price of stock based on the number of tiles in the business. |
|                                                                       | 3) Subtract the price of the stock from current player’s account.             |
|                                                                       | 4) Give the current player a stock of the business.                           |
|                                                                       | 5) If the current player bought less than 3 total stocks go to step 1.        |

### Player keeps stock when a merge occurs
|                      Current player                      |                    Responses from the system                            |   
|:--------------------------------------------------------:|:-----------------------------------------------------------------------:|
| 1) Current player keeps one or more stocks after a merge |                                                                         |   
|                                                          | 2) Keep the stocks in the players account and make the stocks worth $0. |   

### Player exchanges stock when a merge occurs
|                                          Current player                                         |                           Responses from the system                                   |
|:-----------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------:|
| 1) Current player exchanges one or stocks to the new company that is absorbing the smaller one. |                                                                                       |
|                                                                                                 | 2) Remove the stocks of the defunct company from the current players account.         |
|                                                                                                 | 3) Add and equal amount of stock from the new company to the current players account. |
                                        
## Use case Diagram
![Use case Diagram](/images/ProjectAquire_UseCaseDiagram.png "Use case Diagram")
## Acceptance Tests

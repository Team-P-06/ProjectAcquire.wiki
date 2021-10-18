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

### Ending Game
|                    Current player                    | Next player |                     Responses from the system                    |
|:----------------------------------------------------:|-------------|:----------------------------------------------------------------:|
| 1) Announces all chains of hotels on the board are safe |             | 2) Calculates all players net worth And displays winner. Game ends. |
| 3) Plays and makes a chain of hotels with 41 or more    |             |                                                                  |
|                                                      |             | 4) Calculates all players net worth And displays winner. Game ends. |                                     
## Use case Diagram
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/ProjectAquire%20Use%20case%20-%20Page%201.jpeg)

## Acceptance Tests
### Starting a new game
| Starting a new game | Given                                                   | When                                                             | Then                                                                                    |   
|---------------------|---------------------------------------------------------|------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| 1)                  | Both players have names                                 | The first player starts a new game                               | Players get a starting cash value                                                       |   
| 2)                  | Both players can draw a starting tile                   | The first player draws a tile and the second player draws a tile | Determine which player is first in turn order                                           |   
| 3)                  | That we know the turn order and it is the initial round | It is the turn of the current player                             | Current player does initial tile draw and ends turn. Next player becomes current player |  

### Starting a saved game
| Starting a saved game | Given                                                   | When                                 | Then                                                                                    |
|-----------------------|---------------------------------------------------------|--------------------------------------|-----------------------------------------------------------------------------------------|
| 1)                    | There is a saved game file                              | User attempts to access a saved game | Saved game state is loaded..                                                            |
| 2)                    | There is no saved game file                             | User attempts to access a saved game | A message is returned that informs the player that there is no saved game.              |
| 3)                    | That we know the turn order and it is the initial round | It is the turn of the current player | Current player does initial tile draw and ends turn. Next player becomes current player |

### Places a tile and doesn’t create a business 
| Places a tile and doesn’t create a business  | Given                             | When                                                       | Then                                                                                    |
|----------------------------------------------|-----------------------------------|------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| 1)                                           | All companies have been chartered | The player places a tile next to another blank placed tile | Mark the tile as charted and inform the player all companies have been charted already. |

### Player creates a business on their turn
| Player creates a business on their turn | Given                                                                     | When                                               | Then                                                    |
|-----------------------------------------|---------------------------------------------------------------------------|----------------------------------------------------|---------------------------------------------------------|
| 1)                                      | It is the current player’s turn And not all companies have been chartered | Places a tile next to a flipped but unclaimed tile | The player gets to add stock But only 3 maximum stocks  |

### Places a tile but doesn’t have the money to buy a stock
| Places a tile but doesn’t have the money to buy a stock | Given                                                                                                                  | When                                          | Then                                                                                            |
|---------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|-------------------------------------------------------------------------------------------------|
| 1)                                                      | It is the current player’s turn and the current player has enough money to stock in some companies but not others      | The player gets to choose what stocks to buy. | The stocks that cost more than the current player’s current balance are greyed out              |
| 2)                                                      | It is the current player’s turn and the player does not have enough money to buy any amount of stock from any company. | The player gets to choose what stocks to buy  | All stocks in all companies are greyed out. The current player’s turn ends if no merger occurs. |

### Places a tile and merges two or more businesses
| Places a tile and merges two or more businesses | Given                                                                                                                                      | When                                                   | Then                                                                                                                                                                                          |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1)                                              | Current has a tile that can be placed between two or more businesses and one business is larger than all the others.                       | The current player places a tile between the business. | The largest business consumes the next largest business and each player sells, keeps, or trades their stocks for the defunct business. Then again for the next largest business if it exists. |
| 2)                                              | Current player has a tile that can be placed between two or more businesses and the largest business is equal to another largest business. | The current player places a tile between the business. | The two businesses compare tiles and let the player choose what business should survive the merge. Then allow all players to trade, sell, or keep stocks for the defunct businesses.          |

### Player buys stock
| Player buys stock | Given                                         | When                                                        | Then                                                                                                                                                                                          |
|-------------------|-----------------------------------------------|-------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1)                | The current player has money.                 | The current player supplies a number of stocks to purchase. | Calculate the money spent based on the number of stocks purchased. Then remove the money from the player’s account and add the stocks to their account.                                       |
| 2)                | The current player doesn’t have enough money. | The current player supplies a number of stocks to purchase  | Calculate the money spent based on the number of stocks purchased. Then the player doesn’t have enough money to buy the stocks. Then a message tells the player they don’t have enough money. |

### Places a tile between two permanent  businesses
| Places a tile between two permanent businesses | Given                         | When                             | Then                                                                                                                                                                                                                          |
|-------------------------------------------------|-------------------------------|----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1)                                              | The player has a “dead tile”. | The player places the dead tile. | System attempts a merge and sees that both businesses have 11 or more tiles. Then merge cancels and informs the player that it’s dead tile and takes the tile from the player’s hand and gives them a new tile from the pile. |

### Player sells stock when a merge occurs
| Player sells stock when a merge occurs | Given                                                          | When                                                                                                                | Then                                                                                                                                                                        |
|----------------------------------------|----------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1)                                     | The current player has stocks in the defunct company.          | The player supplies a value more than 0 and less or equal to the number of stocks they have in the defunct company. | Calculate the total amount of money that’s worth the number of stocks. Then remove the stocks from the players account and add the calculated money to the players account. |
| 2)                                     | The current player has stocks in the defunct company.          | The player supplies a value more than the number of stocks they have.                                               | Print an error message to the player informing them they don’t have enough stocks to sell.                                                                                  |
| 3)                                     | The current player doesn’t have stocks in the defunct company  | The player tries to sell more than 0 stocks.                                                                        | Print an error message to the player informing them they don’t have any stocks to sell.                                                                                     |

### Player keeps stock when a merge occurs:
| Player sells stock when a merge occurs | Given                                                          | When                                                                                                                | Then                                                                                                                                                                        |
|----------------------------------------|----------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1)                                     | The current player has stocks in the defunct company.          | The player supplies a value more than 0 and less or equal to the number of stocks they have in the defunct company. | Calculate the total amount of money that’s worth the number of stocks. Then remove the stocks from the players account and add the calculated money to the players account. |
| 2)                                     | The current player has stocks in the defunct company.          | The player supplies a value more than the number of stocks they have.                                               | Print an error message to the player informing them they don’t have enough stocks to sell.                                                                                  |
| 3)                                     | The current player doesn’t have stocks in the defunct company  | The player tries to sell more than 0 stocks.                                                                        | Print an error message to the player informing them they don’t have any stocks to sell.                                                                                     |

### Player exchanges stock when a merge occurs
| Player exchanges stock when a merge occurs | Given                                                       | When                                                                                                                                     | Then                                                                                                                                   |
|--------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| 1)                                         | Current player has stocks in the defunct company.           | Current player gives a number of stocks to trade and it’s less than or equal to the number of stock in the defunct company.              | Remove a specified number of defunct company stocks from the player and add the same number of surviving company stocks to the player. |
| 2)                                         | Current player has stocks in the defunct company.           | Current player gives a number of stocks to trade and it’s more than the total amount of stocks the player holds for the defunct company. | Print an error message telling the player they can’t trade more stocks than they currently possess.                                    |
| 3)                                         | Current player does not have stocks in the defunct company. | Current player gives a number more than 0 stocks to trade.                                                                               | Print an error message telling the player they don’t have any stocks to trade.                                                         |

### Saving a current game
| Saving a current game | Given              | When                                        | Then                                           |
|-----------------------|--------------------|---------------------------------------------|------------------------------------------------|
| 1)                    | Current game state | Current player saves the current game state | Save the current game state                    |
| 2)                    | Current game state | Current player saves and exits the game     | Save the current game state and close the game |

### Places a tile and it becomes a dead tile
| Places a tile and it becomes a dead tile | Given                                         | When                                                  | Then                                             |
|------------------------------------------|-----------------------------------------------|-------------------------------------------------------|--------------------------------------------------|
| 1)                                       | Current player has an available tile to place | The tile is placed in between 2 permanent businesses  | The tile placed on the board becomes a dead tile |

### Places a tile next to business with 10 tiles
| Places a tile next to business with 10 tiles | Given                                               | When                                                                   | Then                          |
|----------------------------------------------|-----------------------------------------------------|------------------------------------------------------------------------|-------------------------------|
| 1)                                           | There is a business on the game board with 10 tiles | Current player places a tile connecting to the business with 10 tiles  | The business is now permanent |

### Ending the game
| Ending the game | Given                         | When                                                                    | Then                                                |
|-----------------|-------------------------------|-------------------------------------------------------------------------|-----------------------------------------------------|
| 1)              | There is a current user turn  | User announces that the chains of hotels are safe and declares end game | The user finishes their turn and then the game ends |
| 2)              | There is a current user turn  | User makes a chain of 41 or more hotels                                 | The user finishes their turn and the game ends      |

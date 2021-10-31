## Sequence Diagrams

### Starting a new game
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/SequenceDiagrams/Starting%20a%20new%20game.svg)

### Starting a saved game
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/SequenceDiagrams/Starting%20a%20saved%20game.svg)

### Saving a game
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/SequenceDiagrams/Saving%20a%20game.svg)

### Chooses business to charter
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/SequenceDiagrams/Chooses%20business%20to%20charter.svg)

### Places a tile between 2 or more business
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/SequenceDiagrams/Places%20a%20tile%20between%202%20or%20more%20business.svg)

### Choosing a post merge option
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/SequenceDiagrams/Choosing%20a%20post%20merge%20option.svg)

### End game
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/SequenceDiagrams/End%20game.svg)

### Places a tile and doesn't create a business
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/SequenceDiagrams/Places%20a%20tile%20and%20doesn't%20create%20a%20business.svg)

### Places a tile and doesn't have money to buy stock
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/SequenceDiagrams/Places%20a%20tile%20and%20doesn't%20have%20money%20to%20buy%20stock.svg)

### Places a tile between two permanent business
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/SequenceDiagrams/Places%20a%20tile%20between%20two%20permanent%20business.svg)

### Places a tile next to business with 10 tiles
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/SequenceDiagrams/Places%20a%20tile%20next%20to%20business%20with%2010%20tiles.svg)

### Player buys a stock
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/SequenceDiagrams/Player%20buys%20a%20stock.svg)

### Player exchanges stock when a merge occurs
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/SequenceDiagrams/Player%20exchanges%20stock%20when%20a%20merge%20occurs.svg)

### Player keeps stock when a merge occurs
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/SequenceDiagrams/Player%20keeps%20stock%20when%20a%20merge%20occurs.svg)

### Player sells a stock
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/SequenceDiagrams/Player%20sells%20a%20stock.svg)

### Player trades a stock
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/SequenceDiagrams/Player%20trades%20a%20stock.svg)

## Implementation Class Diagram
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/Implementation%20Class%20Diagram.svg)

## UI Design
### Home Screen
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/Wireframes/Home%20Screen.jpg)
### Board (With Available Stocks)
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/Wireframes/Board%20Game.jpg)
### Board (With Available Chains)
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/Wireframes/Hotel%20Pop%20Up%20(More%20Chains).jpg)
### End Screen
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/Wireframes/End%20Game.jpg)

## Design Patterns
Notes:
The board class needs to be implemented as a singleton so we only have one instance of a board every time. Creating many board instances without a singleton will cause the game to run way to slow and waste of memory considering how big the board is. Updating the board after every turn will be way easier with only one singleton involved.
An observer pattern will also be used to update our game board consistently. 


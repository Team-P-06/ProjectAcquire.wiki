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
![](https://github.com/Team-P-06/ProjectAcquire/blob/main/images/Conceptual%20Design%20CS2263%20ProjectAquire%20-%20Conceptial%20design%20wo%20notes.svg)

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

An observer pattern will also be used to update our game board consistently. With the implementation of this observer we can create a basic adapter that can update the board with ease. As seen from the top right of our class diagram we implemented this concept with the help of Professor Griffith's idea. 
 
The next design pattern that is considered is an iterator to see who has the next turn available and then play that said turn. In order to implement this design we added the has turn method and place card method if the turn method returns true. This will allow traversal of elements throughout our system.

Our goal is to create classes that are loosely coupled with one another so we can change and grow our program efficiently, but certain classes like the board class is highly dependent on other classes which is a tightly coupled problem. It will be okay for now but in order to make our project loosley coupled we need to make sure every class isn't highly dependent on other classes throughout the system.

Since we are dealing with many different objects that control different parts of the game, encapsulation will be very important to implement throughout our system. For example the company objects can be created and we can set the elements of the company object outside of the actual company class using encapsulation from the actual company class. 

Aside from the class diagram design patterns, we have the UI which should be based around the user being "in the center of the application" meaning the user can easily do any action they want that is available in the actual in person board game. Simple designs and typography with plain colors that are pleasing to the eye will be very important when designing the wire frame for this project. Keep in mind of certain color blind situations that make colors look the same while making the game fun for everyone even if they can't properly see the colors of certain hotel. A simple home screen and board that is easy to use and pleasing to the eye will put the application above and beyond other acquire gaming applications.
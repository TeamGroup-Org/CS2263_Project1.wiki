# Sequence Diagrams
## Begin Game
![Sequence Diagram for Begining A Game](images/Sequence/UC01.png "Beginning Game Sequence Diagram")


## Playing a Tile
![Sequence Diagram for Playing a Tile](images/Sequence/UC02.png "Tile Play Sequence Diagram")

## Tile Played Between two Corporations
![Sequence Diagram for Merging a Corporation](images/Sequence/UC03.png "Merging a Corp Sequence Diagram")

## Buying Stocks
![Sequence Diagram for Buying Stocks](images/Sequence/UC04.png "Buying Stocks Sequence Diagram")

## Drawing a Tile
![Sequence Diagram for Drawing a tile](images/Sequence/UC05.png "Drawing a Tile Sequence Diagram")

## Ending the Game
![Sequence Diagram for Ending the Game](images/Sequence/UC06.png "Ending the Game Sequence Diagram")
# Implementation Class Diagram
![Class Diagram](images/Sequence/Class.jpeg "Class Diagram")

# Design Patterns
### Two new classes were added to adhere to the single responsibilty principle. TileTray will handle giving out tiles, CorporationTray will hold corporation information. 
### Duplicate code was removed to adhere to the "DRY" principle. 
### Loose Coupling: Certain Class no longer have access to other classes (no longer associated).
### Loose Coupling: Board no longer depends on tiles or buildings. 
### Seperation of Concerns: UI class can no longer directly interact with the board. StockMarketTray can no long affect the board. UI no longer directly associated with Banker class. 
### Principle of Least Knowledge: Classes that shouldn't have had access to other classes had access removed. 
### Facade Design Pattern: Users can no longer directly interact with classes. 

# UI Design
## Home Screen
![Home Screen Design](images/Wireframes/HomeWireframe.png "Home Screen Wireframe")

## Main Screen
![Main Screen Design](images/Wireframes/MainWireframe.png "Main Screen Wireframe")

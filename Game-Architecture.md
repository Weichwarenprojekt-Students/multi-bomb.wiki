# Technology
For the application itself, we are going to use Java 11 and the Framework Swing.

## Dependencies
- Google GSON Library ([JAR-Download](https://search.maven.org/remotecontent?filepath=com/google/code/gson/gson/2.8.6/gson-2.8.6.jar))

### Add Library in IntelliJ
1. Open File -> Project Structure -> Libraries
2. Click on "+" and add the *.jar file containing the library


# Game Architecture
## Overview
- Menu/Settings: Apu
- Multiplayer: Philipp
- Engine: Jonas, Tim
- Map editor: Konne

## Graphical User Interface
Since swing is pretty old, the default components are pretty ugly. That is why we are using custom components (Classes that extend the custom components). Like that, we can easily change the style of the GUI. The naming convention for those custom components is MB\<Name of the component without J\>. A JButton would be MBButton then.

The entry point for the application is the MB.java in the General package.

## Map
### Elements on Map
- Spawn Points
- 2D Array with Map information (Obstacles 17x17)
- Actual size is 19x19 because of the surroundings
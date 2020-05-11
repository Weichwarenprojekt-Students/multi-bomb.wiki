# Technology
For the application itself, we are going to use Java 11 and the Framework Swing.
# Game Architecture

## Overview

- Menu/Settings: Apu
- Multiplayer: Philipp
- Engine: Jonas, Tim
- Map editor: Konne

## Graphical User Interface

Since swing is pretty old, the default components are pretty ugly. That is why we are using custom components (Classes that extend the custom components). Like that, we can easily change the style of the GUI. The naming convention for those custom components is MB\<Name of the component without J\>. A JButton would be MBButton then. 

## Map
### Elements on Map
- Spawn Points
- 2D Array with Map information (Obstacles)
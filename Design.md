This is a protoype wich lacks lots of features, the focus of this development is the functionality of the game and aesthetic decisions will be taken when the main features of the game work.

## Principles

* The code is Javascript so try to not use external frameworks while developing.
* Try to keep it simple please.
* Use the `import _module_ from _path_` and the `export default _module_` to separate files while developing.
* Use `const` Javascript objects to declare singleton objects and functions with prototypes for instantiable objects.

## Code structure

* **/** Contains configuration files and folders, index.html file and the src and dist folders.
* **/dist** Contains distribution files like index.html for distribution and its associated javascript files.
* **/src** Contains the index.js which has the main loop of the game and the intialization of the game.
* **/src/globals** Contains global objects that are used on many different parts of the game.
* **/src/neuron** Contains auxiliar algorithms like noise functions or base objects for other parts of the game.
* **/src/screens** Contains the screens and screenStack object that are called on the main loop.
* **/src/game_menu** Contains the menus of the game.
* **/src/world_map** Contains everything related to the world map, like the worldGenerator or the worldDrawer objects.
* **/src/resources** Contains the logic of different resources of the game like the wild life or the natural resources of the world.
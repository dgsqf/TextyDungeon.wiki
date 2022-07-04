A game is represented by a json file


A game has an inventory and values which are string float pairs

a game is composed of two types of objects,
1. Encounters
2. Actions

Encounters are composed of a description and a list of Actions

Actions are composed of
* A description
* A list of strings representing the items to add to the inventory (each items is represented by a string)
* A list of strings representing the items to remove from the inventory
* A list of value changes (see values page)
* A condition (see condition page) 
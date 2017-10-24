# Crafting Wiki #
Crafting is an esolang based on Minecraft's crafting system.  All instructions are given as 3x3 grids of ingredients.  Each recipe creates a new element that can then be used to craft bigger and better things.

## Basic Syntax ##

Run Crafting.jar from terminal by typing ```java -jar Crafting.jar```.  You should see a prompt that looks something like this:
```
Crafting Interpreter Version 1.0.0
Type h for help and q to quit

Loaded 10 recipes
> 
```
Ingredients are the basic building blocks that are used in many recipes.  They are bound to a single character representation used to access them.  Here are some examples:
- wood (+)
- stone (s)

Typing the character of an ingredient into the prompt will return its human readable name.
```
> +
wood
> s
stone
```
Recipes define the ways ingredients can be added together to form new ingredients.  Recipes are represented as 3x3 grids containing the character shorthands for ingredients.  Recipes can be executed by typing this grid in 3 rows at the prompt.
```
> +++
-  / 
-  / 
pickaxe
```
This will return an ingredient and print its name to the screen.  This item can also be bound to a single character  name by adding a 4th character to row 2
```
> +++
-  / p
-  / 
> p
pickaxe
```
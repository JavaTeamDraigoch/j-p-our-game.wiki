Diablo type [Java game](http://www.gametutorial.net/article/Java-game-framework) with [isometric](http://gamedevelopment.tutsplus.com/tutorials/creating-isometric-worlds-a-primer-for-game-developers--gamedev-6511) projection.

Using [slick+lwjgl](https://www.youtube.com/playlist?list=PL210C2267A8922854)  

* 800x600px total window, 780x450 map area (10x10 grid visible of 20x20 tile level), 10px border up and sides, the rest for menu.
    1. level maps are 20x20 tiles, 10x10 tiles are visible on screen (grapic bellow shows 15, which is out of date.)
    1. Fog of war
    1. plan for three levels for this project.

* To get to next level: 
     
    1. Level 1 - Corridor with few branches for "hidden" items. Defeat Boss to see exit tile. 
    1. Level 2 - Labyrinth / full area clear => more experience/ the boss will be more equivalent     
    1. Level 3 - Explorer Area / Hunt and kill'em all and go to boss or kill several monsters and go to the boss

* Players
    1. Classes:
          1.   Barbarian
          1.   Witch
    1. Attack:
          1.   melee
          1.   spell
    1. Diagonal movement only

* Enemies
    1.  Crusher
    1.  Wizard
    1.  boss

* Drops 
    1. Health
    1. Sword
    1. Wand
    1. Armor

* Tiles 
    1. Grass
    1. Sand
    1. Wall (several types)
    1. Exit

![](https://github.com/JavaTeamDraigoch/j-p-our-game/blob/master/design/BasicGrid-screen800x600.png)
![](https://github.com/JavaTeamDraigoch/j-p-our-game/blob/master/design/basicGrid20x20.png)
![](https://github.com/JavaTeamDraigoch/j-p-our-game/blob/master/design/basicClasses.png)
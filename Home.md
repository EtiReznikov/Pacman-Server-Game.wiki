Welcome to the Ex4 wiki!
In the Ex4 the user can choose between two modes of the game: regular mode, and automatic mode.
the below paragraph will explain on the automatic mode and the stages of our thinking when we created it.
The automatic mode conatains two class: 
1. The fisrt one conatains all the info of the ostacles that are expressed through boxes such as: ArrayList of the boxes that conatians all the corners of each box, ArrayList of the valid corners (Points thar not found inside of another box), ArrayList that conatians all the neighbord of every valid point (neighbord means that the two points are not separated by any box).
2. The second one conatains objects of box info and game. Fisrt it puts the player at a start point depened on the objecsts of the game (pacmans and fruits), finally it search the closest fruit to the player by using the "dijkstra" algorithm.

<img src="image/CD.png">

![classDiagram](file:///C:/Users/etire/OneDrive/%D7%9E%D7%A1%D7%9E%D7%9B%D7%99%D7%9D/%D7%9E%D7%95%D7%A0%D7%97%D7%94%20%D7%A2%D7%A6%D7%9E%D7%99%D7%9D/CD.png)
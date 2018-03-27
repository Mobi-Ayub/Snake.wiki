# Team and Title Details

The title of the project is _**Snake**_. 
This project is being undertaken by students of **Team 3** in
_Development Project 1: Tools and Practices_ members of Team 3 are:
1. Mubashir
2. Tasdid
3. Marcus
4. Chun Wei
5. Li Wei

***

# Overview of the gameplay

## Description and Overview!

![](images/SnakeGame.PNG)

The game _**Snake**_ is based on an old platform game played on Nokia phones in the 90s. 
It has no story and the game itself has the player controlling a 'Snake' which can be moved around. 
The objective is to eat as many pellets as possible without consuming yourself or hitting the walls
of the game. 

## Target Platform 
The target platform for the game is any computer that can
run C# applications and has a functional keyboard to
control the movements of the snake.

## Visual Style 
The visual style of the game is absolutely minimalist,
the snake is made of  plain black circles as such:

![](images/Snake.PNG)

The pellets are made of smaller purple circles as such:

![](images/Pellets.PNG)

The background of the game is a plain grey board as such:

![](images/Background.PNG)

## Audio Style 
The game has no audio functions and is played mute.
***

# Game screens and flow

![GameFlow](SnakeGameFlow.PNG)

The game starts with an initial screen which is also the only screen of the snake game. There are two buttons in the screen. One of them is start and pause button and the other one is dare button. When the user presses the start/pause button the game begins or, gets paused. The dare button is for level up in the game which is basically adding more food for the snake. It gives random pop up message and then allows the user to level up or, add more food. Initially the previous game score is saved on the screen. Then there are two different ways the game ends which are hitting the wall and self-hitting. While playing the game the user can also level up by pressing the dare button but the game would not get paused and it will show pop up message. 

***

# User interface

![User-Interface](Description.png)
The user-interface of Snake game using a simple format, which contain a start or pause button, score display, game display and a button that can give different situation(eg. give more food in the game).

![User-Interface](Darebutton.PNG)
![User-Interface](getfood.PNG)
When you click this button, it will show you different situation. But, when it show "have some food:)", you may get more food in the game before game start or while playing. 
 
![User-Interface](Hitself-IF.PNG)
It will show "Hit SELF - GAME OVER" when you loose the game with hitting the snake itself.

![User-Interface](HitWall-IF.PNG)
It will show "Hit WALL - GAME OVER" when you loose the game with hitting the wall.

***
# Gameplay
The snake are freely to move anywhere within the box. The change of directions will start from the head of the snake. 
Player will gain 1 points for each food eaten, as a result the snake will grow longer.
If any of the conditions below occurs it will be instant game over and the game will be restarted.
Head of the snake hits the wall (or) head of the snake hits its body. 

***

# Assets
1.One background image for the game.
2.Sound effect when the snake eat a food.
3.Sound effect when the snake hit the wall.

***
# Functional Issues
In the Snake Master game screen there is a button with the tag “I Dare You to Press Me”, which essentially adds more food for the snake in the game. But it only adds the food on a random number basis from 0 to 3. 

![issue1](FI1.JPG)
![](FI2.JPG)
If it matches random number 3, then only the game adds food for snake with a pop-up message and the rest of the times there are also popup messages but doesn’t level up. Also when the popup message occurs or the dare button is pressed the game does not get paused. So the player has to close the message box then move the snake, while the game is still going on in the background. 
![](FI3.JPG)
In the figure above shows that the game is not pausing. Also the score box only saves the score from the previous game, even that gets removed when a player starts a new game. When the game is reset, the highest score doesn’t get saved anywhere. 
![](FI4.JPG)
***
# Conversion of Codes Issue
Conversion of codes can be not needed as the program is a fully pure C# program. The conversion of codes also requires a level of understanding on programming languages and it might consumes a lot of time and skills. Since we do not really have the time and skills it will be better if we just stick on the original pure C# of the program codes.
***
# List unused resources and code
a)	System.Linq; System.Collections.Generic; System.Threading.Tasks; is unnecessary usings in Program.
![Unused list](ProgramFile.PNG)
b)	Using System.ComponentModel; System.Data; System.Linq; System.Text; System.Threading.Tasks; System.Diagnostics; is unnecessary usings in Form1.
![Unused list](FormFile.PNG)
c)	Usings System.Text; System.Threading.Tasks; is unnecessary usings in SnakePlayer.
![Unused list](SnakePlayer.PNG)

***
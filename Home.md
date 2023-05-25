# App05 - Planet Defence

## Description
A recreation of the classic arcade game "Space Invaders".
Planet Defence is a game where you are the sole defender of Earth from an alien invasion. You must survive all 3 waves of the aliens attacks by shooting out all enemy ships before they reach Earth.

#### Objective = Survive all 3 waves

## Features
1. Player can move left to right, using A and D.
1. Player can shoot using SPACE
1. Enemy ships will move down from the top of the screen
1. Enemy ships will move side to side and bounce off the sides of the screen
1. Enemy ships will come in 3 waves
1. When the player shoots the enemy ships, they will disappear from the screen
1. If an enemy ship reaches the bottom of the screen the game will be over
1. If an enemy ship collides with the player the game will be over
1. There will be 3 different enemy ships with different health
1. Killing ships will increase points depending on the enemy ships health

## Case Diagram
![](https://github.com/triciaglassborow/PlanetDefence/blob/master/App05/App05/Screenshots/Case%20Diagram.png)
## Class Diagram
![](https://github.com/triciaglassborow/PlanetDefence/blob/master/App05/App05/Screenshots/Screenshot%202023-05-25%20102044.png)

## Testing
### Start
![](https://github.com/triciaglassborow/PlanetDefence/blob/master/App05/App05/Screenshots/Start.png)
### Wave 1
![](https://github.com/triciaglassborow/PlanetDefence/blob/master/App05/App05/Screenshots/Round%201.png)
### Wave 2
![](https://github.com/triciaglassborow/PlanetDefence/blob/master/App05/App05/Screenshots/Round%202.png)
### Wave 3
![](https://github.com/triciaglassborow/PlanetDefence/blob/master/App05/App05/Screenshots/Round%203.png)
### Lose
![](https://github.com/triciaglassborow/PlanetDefence/blob/master/App05/App05/Screenshots/Lose.png)
### Win
![](https://github.com/triciaglassborow/PlanetDefence/blob/master/App05/App05/Screenshots/Win.png)

### Black Box Testing
| Test No | Test | Data Entered/ Condition | Expected Result | Actual Result | Comments |
| ---- | ---- | ---- | ---- | ---- | ---- |
1 | Start Game | Enter | Wave 1 starts | wave 1 starts | Correct
2 | Shooting | Space | Projectile fires | Projectile fires | Correct
3 | Enemy Gets Hit | Projectile Colliding | Projectile returns to player position | Projectile returns to player position | Correct
4 | Enemy Loses life| Projectile Colliding | Lives + 1 | Lives + 1 | Correct
5 | Blue Enemy Dies | Lives = 1 | Blue Enemy disappears | Blue Enemy disappears | Correct
6 | Red Enemy Dies | Lives = 2 | Red Enemy disappears | Red Enemy disappears | Correct
7 | Green Enemy Dies | Lives = 3 | Green Enemy disappears | Green Enemy disappears | Correct
8 | Wave 2 | All wave 1 Enemies are dead | Wave 2 Enemies appear | Wave 2 Enemies appear | Correct
9 | Wave 3 | All wave 2 Enemies are dead | Wave 3 Enemies appear | Wave 3 Enemies appear | Correct
10| Player Dies | Enemy collides with Player | Game Over Screen | Game Over Screen | Correct
11 | Enemies Win | Enemy Reaches the Bottom of the Screen | Game Over | Nothing | Incorrect

## Evaluation
* 
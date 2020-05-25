# Different Scene 

**Definition** : Scenes contain the environments and menus of your game. Think of each unique Scene file as a unique level. In each Scene, you place your environments, obstacles, and decorations, essentially designing and building your game in pieces.

Our game is currently composed of 4 Scenes:

## Main Menu

The player has here 3 options :
- PLAY button : start playing the game
- LEADERBOARD button : check his overall ranking and his weekly ranking
- QUIT button : quit the game
![Main Menu](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/MainMenuScene.png) 

## Loading

This scene is here to warn the player that the app is running for different reasons : 
- Calculation
- fetching new questions
- etc

![Loading Scene](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/LoadingScene.png)

## Game Scene

This is the main scene where the user play the game.

![Game Scene](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/GameScene.png)

## Leaderboard 

Work in progress

# Bird move

# How is the ground generated

# How the back ground created 

# Spawning of the floating objects

Once the bounds are set up the floating objects are spawned with respect to probability distribution:
The floating objects are spawned at random frequency ( f follow a uniform distribution between f1 = 1/0.8 =1.25 and f2 = 1/1.2= 0.8333) -> unpredictability
The type of object spawned is chosen based on probability -> unpredictability
- Trash —> 70% 
- Speed Ring —> 25%
- Deadly Question —> 5%
To perform the selection we generate a uniformly generated float “randomSelector” between 0..1.
- 0 <= randomSelector < 0.70 —> Trash
- 0.70 <= randomSelector < 0.95 —> Speed Ring
- 0.95 <= randomSelector < 1 —> Deadly Question 

# Question generation

# Boat Speed 

# Game Score

# Game Over UI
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

# Camera

A Camera is a device through which the player views the world.
A screen space point is defined in pixels. The bottom-left of the screen is (0,0); the right-top is (pixelWidth,pixelHeight). The z position is in world units from the Camera.

A world space point is defined in global coordinates (for example, Transform.position).

# Fish move

**Definition of Game Objects** : GameObjects are the fundamental objects in Unity that represent characters, props and scenery. They do not accomplish much in themselves but they act as containers for Components, which implement the real functionality.

The **Fish** is the GameObject, the main character, that the user can control. It contains a **Rigidbody2d** which puts it under the control of the physics engine. By itself, this means that the avatar will be affected by gravity and can be controlled from scripts using forces. By adding the appropriate collider component, the sprite will also respond to collisions with other sprites. 

Here the **Fish** movement is constrains to the vertical axis. While playing it falls naturally and by pressing the space bar, its **Velocity** varies to make is move upward.

```c#
private void Jump()
    {
        birdrigidbody2D.velocity = Vector2.up * JUMP_AMOUNT; 
    }
```

During the game the gravity of the **Fish** is inverted for certain cases. Pressing the space bat will result in downward movement.

# How is the ground generated

## Description

The game is designed so that the **Fish** remains in the centre of the scene and everything else moves horizontally from the left to the right. It gives the illusion that the **Fish** is moving forward.

The ground is composed of 2 types of objects, **Pipe** and **Reef**. Different types create a more lively environment. 

![Ground](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/Ground.png)

## Explanation

### The ground GameObject are created beyond the left bound of the camera

The createdGapPipes() calls the prefabs (pf) of the **Pipe** and the **Reef** and create a GameObject

```c#
public static void CreatePipes()
{
   Transform pipe = Instantiate(GameAssets.GetInstance().pfPipe);
   pipe.position = new Vector3(xPosition, yPosition);
}

public static void CreateReefs()
{
   Transform reef = Instantiate(GameAssets.GetInstance().pfReef);
   reef.position = new Vector3(xPosition, yPosition);
}
```

### The ground GameObject are slowly shifted to the left.

```c#
public void Move(float speed)
        {
            reefTransform.position += new Vector3(-1, 0, 0) * speed * Time.deltaTime;
        }
```

### until they are outside of the camera view and where they are destroyed

```c#
if (pipe.GetXPosition() < MyGlobals.DESTROY_X_POSITION)
            {
                pipe.DestroySelf();
            }

if (reef.GetXPosition() < MyGlobals.DESTROY_X_POSITION)
            {
                reef.DestroySelf();
            }
```

# How the back ground created 

# Spawning of the floating objects

Once the **Fish** location boundaries are defined the floating objects are spawned based on probability rules:
The floating objects are spawned at random frequency **f**. **f** follows a uniform distribution between **f1** and **f2** to make the game unpredictable. **f1** and **f2** evolve along the game to increase the difficulty.

Then the type of floating object spawned is also chosen based on a probability distribution. To perform the selection we generate a uniformly generated float “randomSelector” between 0..1.
- Trash —> 70% —> 0 <= randomSelector < 0.70 —> Trash
- Speed Ring —> 25% ->0.70 <= randomSelector < 0.95 —> Speed Ring
- Deadly Question —> 5% -> 0.95 <= randomSelector < 1 —> Deadly Question 

```c# 
private void HandleFloatingObjectSpawning()
    {
        spawnFloatingTimer -= Time.deltaTime;
        if (spawnFloatingTimer < 0)
        {
            spawnFloatingTimer = spawnFloatingTimerMax + Random.Range(-0.2f, 0.2f);
            randomSelector = Random.Range(0f, 1f);
            if (0f <= randomSelector && randomSelector < 0.70f) // Trash
            {
                HandleObstacles.CreateGarbage(garbageList);
            }
            else if (0.70f <= randomSelector && randomSelector < 0.95f) // Speed Ring
            {
                HandleSpeedRing.CreateSpeedRing(MyGlobals.SPAWN_X_POSITION + birdScript.transform.position.x, speedRingList);
            }
            else // Deadly Question
            {
                float minHeight = 10f;
                float maxHeight = 40f;
                float height = Random.Range(minHeight, maxHeight);
                HandleQuestionBlob.SpawnQuestion(height/2 , MyGlobals.SPAWN_X_POSITION, questionBlobList);
            }
        }
    }
```

# Question generation

# Boat Speed 

# Game Score

# Game Over UI
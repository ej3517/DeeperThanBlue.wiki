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

### No waste of memory -> recycle your objects using prefabs.

**Prefabs definition** : Unity’s Prefab system allows you to create, configure, and store a GameObject complete with all its components, property values, and child GameObjects as a reusable Asset. The Prefab Asset acts as a template from which you can create new Prefab instances in the Scene

The game is somehow periodic as the **Pipes** and **Reefs** are continuously spawned. In order to optimise this a characteristic, GameObjects are created during the game using prefabs and destroy when they become useless to the game. As the result the number of GameObject on the scene is almost constant. It reduces the computational cost of the game while and running and prevents the Engine to encounter any memory limitation.

### Colliders

Both Pipes and Reefs are bounded by **2DColliders** that are triggered when never then come in contact with the **Fish Collider** in which case the gravity is inverted to force the player to be always in motion.

# How the back ground created 

The background is composed of a **Quad**, it is a a 3D GameObject that represents flat surfaces in Unity (a **Plane** could have been an alternative alternative).

The Texture/Image associated to the **Background** is set to *Repeat Wrap Mode* which mean the texture will be tiling on the **Quad**. This mode will make the texture repeat itself infinitely if the size of the quad increases or if the offset changes. Here, the offset is incremented to shift the Texture to the left in order to animate the Background.

```c#
void Update()
    {
        material.mainTextureOffset += offset * Time.deltaTime;
    }
```

Tiling in somehow tricky for custom images as the left and right bounds must be the same so the that the shift gives the illusion that the BackGround is an infinite. The final result is a scrolling repeating background that is actually static.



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

# Question Generation

# Boat Speed 

# Coding Challenge
![CodingChallengeScene](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/CodingChallengeScene.png)
## Description
The coding challenge aims to teach children the fundamental reasoning behind programming. This is done by using a simple drag and drop interface for them to create their programs. The blue [Blocks Area](#Blocks-Area) bellow shows which blocks they can use as well as making it clear what each block does. The user can drag blocks from here over to the red [Coding Area](#Coding-Area) on the right to build their programs. When the user presses play, the green arrow will guide them through their program and showing the output in the [Game Area](#Game-Area).
## Design Decisions
## Blocks Area
[Currently under development]

The blocks use a polymorphic approach so that they can easily link together and be traversed by a single function call. Each program block inherits from the _block_ class. Most blocks have the same implementation of a function, so it will not overload the base class. An example of this is the validate function. As most blocks do not directly depend on another block and the structure will always be valid. 

```c# 
    public virtual bool Validate()
    {
        if(belowBlock==null)
            return true;
        else
            return belowBlock.Validate();
    }
```

However, the loop block would need to check if the content of it's loop is valid as well as the blocks after. The block therefore needs to have an overridden version of the validate function. To make this block true, the loop content and what comes after both have to be valid.

```c# 
    public override bool Validate()
    {
        bool inside, below;

        if (loopNext == null)
            inside = false;      //Change to allow empty scopes
        else
            inside = loopNext.Validate();

        if (belowBlock == null)
            below = true;
        else
            below = belowBlock.Validate();

        return inside && below;
    }
```
![Polymorphism](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/BlockInheritance.png)



<!---
Write about some blocks and how they are overloaded
-->

## Coding Area
The coding area is where the user will create the program. After dragging blocks over from the blocks area they can reorganise them as they wish. The area is also scrollable if more space is required.

Blocks can be dragged around and dropped on top of other blocks to link them together. Several blocks can be dragged at once by only moving the top block. This is also how you split connected blocks. 

The bin is used to remove blocks that are not needed. The user can either drag a single block or a section of blocks on to the bin to delete them. They can also click the bin to have the option to delete all blocks. 

Once the user has built their program they can hit the play button which will always be pointing next to the start block. The start block can neither be moved nor deleted. The first thing that is done is to check if the program is a valid structure. If it is not, the program will not run at all. Each block behaves differently as explained in the block area section above. As the program is traversed each block will send off a different event to be caught by the game area. 

## Game Area
The game area is where the user can see the map they need to navigate through. The grid-map is currently being loaded from a file and scaled to fit the given area.
The map file can currently contain the following symbols to specify the state of a cell:
+ o - Indicates an empty cell
+ x - Indicates an occupied cell
+ s - Indicate the starting point
+ e - Indicates the end   

When the user hits the play button in the coding area, the button will fire off events as it traverses the program. These events will be caught by the game area which will update the grid. 

# Game Score

# Game Over UI

# Profile Scene

The profile scene is the place where the user can access their personal best scores and have access to a list of the questions that were not answered correctly or remained unanswered in the past. This enables to view the questions, together with an explanation on the correct answer. 

The scene can be accessed with buttons both from the MainMenu and the GameOver windows. Once in scene, the left part of the screen remains fixed as a menu, whilst the right side changes according to what the player decides to view.

# Teacher Platform

The teacher platform will be the central place in which the teacher or supervisor will be able to submit new questions for their students as well as keeping track of the students engagement.  

![Form for teacher](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/formBasis.png)

After submission, the teacher can head to the questions report and track the most hard working students from the class as well as the number of times each students participates in the game. 

The management of this data is done with a local MongoDB framework database and a javascript local run server. At this stage, this local management approach is the easiest and most reliable to implement, however it is important to note a final solution would very likely host the servers on a Cloud based platform. 

The link between the Unity Game and the local database will be made through an HTTP request to the 

# Database classes:
## Question database

| Module |         Questions         |  Difficulty | Number Question | Answer 1 | Answer 2  | Answer 3 |
|:------:|:-------------------------:|:-----------:|:---------------:|----------|-----------|----------|
| French | How do you say a canvas ? | Easy / Hard |        3        | toile    | sac       | cave     | 

## User account data 
| User |      Email    | Password | School | Classes | Highest score | Modules signed up |
|:----:|:-------------:|:--------:|:------:|:-------:|:-------------:|:-----------------:|
| jmb  | jmb@mail.com  |   fakeP  |  ICL   |   EEE   |      24       |  {ENG, MAT, SCI}  |

## Teacher account data 
| User |     Email    | Password | School |   Classes  | Modules taught | 
|:----:|:------------:|:--------:|:------:|:----------:|:--------------:|
| tom  | tom@mail.com |  fakeT   |   ICL  | {EEE, BIO} |   {ENG, MAT}   |

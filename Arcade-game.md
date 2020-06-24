## Arcade game

### Unity

Unity is the game engine where are going to design our 2D game. As game designers, our role is going to create scenes, levels and sprites, to apply 2D physics to the GameObjects, to write scripts and to add audio and animation.

### Scenes 

**Definition** : Scenes contain the environments and menus of your game. Think of each unique Scene file as a unique level. In each Scene, you place your environments, obstacles, and decorations, essentially designing and building your game in pieces.

Our game is currently composed of 7 Scenes:

![Game Architecture](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/game-architecture.png)

### Handle GameObjects

**Definition of Game Objects** : GameObjects are the fundamental objects in Unity that represent characters, props and scenery. They do not accomplish much in themselves but they act as containers for Components, which implement the real functionality.

#### The Fish Object example

##### Rigidbody2D

The **Fish** is the main character of the game, it is the only GameObject that the user can control. 

It contains a **Rigidbody2d** which puts it under the control of the physics engine. By itself, this means that the avatar will be affected by gravity and can be controlled from scripts using forces. Although physics is outside of the scope of the project, having a basic understanding of it will help us design some realistic behaviours.

For instance, here the **Fish** movements are constrained to the vertical axis. While playing, the fish falls naturally because of the gravity . The only command available for the player is to modify the **Fish**'s vertical **Velocity** to make it move upward by pressing the space bar.

```c#
private void Jump()
    {
        birdrigidbody2D.velocity = Vector2.up * JUMP_AMOUNT; 
    }
```

##### Colliders

Now that we have added a Rigidbody2D to the **Fish**, it has a mass and it can interact with forces applied to it. However, it also needs to to understand when it comes in contact with these other elements. The **Fish** needs a collision type that will allow it to be affected by these forces it comes in contact with. There are different collision types available to us. We will use here 2 **Circle collider 2D** to cover the entire **Fish** sprite. 

**Is trigger** is an important collider attribute, it triggers an event when it colliders with another GameObject. In the **Game Scene**, all the GameObjects but the **Fish** have their **Is trigger** unchecked. This means that when the **Fish** collides with any of the other GameObject, an even is triggers.

Example : ```Fish collides Boat -> event = Game Over```  

### Object Spawning

#### Comparison of the two options to spawn objects 

Instantiate() and Destroy() are two useful methods and they both requires minimal CPU time. However, for objects created during gameplay that get destroyed quickly in vast numbers, the CPU needs considerably more time.

Additionally, Unity uses Garbage Collection to deallocate memory that’s no longer in use. Repeated calls to Destroy() frequently trigger this task, and it slows down CPUs and introduces pauses to gameplay. This behaviour is critical in our game as we are continuously spawning new objects throughout the gameplay.

**Object pooling** consists in pre-instantiating all the objects you’ll need at any specific moment before gameplay. Instead of spawning new objects and destroying old ones during gameplay, the game reuses objects from a *pool*.

As our experience grew during the project, the first objects we designed are generated with the ```Instance()/Destroy()``` methods but the last ones were designed using **Object Pooling**.

![Object Spawning](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/spawningObjectExplained.png)

#### The ```Instance()``` and the ```Destroy()``` methods explained with the ground generation

The game is designed so that the **Fish** remains in the centre of the scene and everything else moves horizontally from the left to the right. It gives the illusion that the **Fish** is moving forward.

The ground is composed of 2 types of objects, **Pipe** and **Reef**. Different types create a more lively environment. 

![Ground](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/GameSceneObjects.png)

The ground GameObject are created beyond the left bound of the camera.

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

The ground GameObject are slowly shifted to the left.

```c#
public void Move(float speed)
        {
            reefTransform.position += new Vector3(-1, 0, 0) * speed * Time.deltaTime;
        }
```

Until they are outside of the camera view and where they are destroyed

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

##### No waste of memory -> recycle your objects using prefabs.

**Prefabs definition** : Unity’s Prefab system allows you to create, configure, and store a GameObject complete with all its components, property values, and child GameObjects as a reusable Asset. The Prefab Asset acts as a template from which you can create new Prefab instances in the Scene

The game is somehow periodic as the **Pipes** and **Reefs** are continuously spawned. In order to optimise this a characteristic, GameObjects are created during the game using prefabs and destroy when they become useless to the game. As the result the number of GameObject on the scene is almost constant. It reduces the computational cost of the game while and running and prevents the Engine to encounter any memory limitation.

#### Other moving GameObject

List of the GameObjects that use the ```Instance()```/```Destruction()``` option to be generated :
* The trash : ```Obstacles``` class
* The shell : ```SpeedRing``` class
* The Skull : ```QuestionBlob``` class

#### Object pooling explained with the Quiz Game

![QuizGame](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/QuizGameScene.png)


```C#
// A very simple object pooling class
public class SimpleObjectPool : MonoBehaviour
{
    // the prefab of the answer button
    public GameObject prefab;
    // collection of currently inactive instances of the prefab
    private Stack<GameObject> inactiveInstances = new Stack<GameObject>();

    // Returns an instance of the prefab which is here an answer Button
    public GameObject GetObject() 
    {
        GameObject spawnedGameObject;

        // if there is an inactive instance of the prefab ready to return, return that
        if (inactiveInstances.Count > 0) 
        {
            // remove the instance from the collection of inactive instances
            spawnedGameObject = inactiveInstances.Pop();
        }
        // otherwise, create a new instance
        else 
        {
            spawnedGameObject = Instantiate(prefab);

            // add the PooledObject component to the prefab so we know it came from this pool
            PooledObject pooledObject = spawnedGameObject.AddComponent<PooledObject>();
            pooledObject.pool = this;
        }

        // enable the instance
        spawnedGameObject.SetActive(true);

        // return a reference to the instance
        return spawnedGameObject;
    }

    // Return an instance of the prefab to the pool
    public void ReturnObject(GameObject toReturn) 
    {
        PooledObject pooledObject = toReturn.GetComponent<PooledObject>();

        // if the instance came from this pool, return it to the pool
        if(pooledObject != null && pooledObject.pool == this)
        {
            // disable the instance
            toReturn.SetActive(false);

            // add the instance to the collection of inactive instances
            inactiveInstances.Push(toReturn);
        }
        // otherwise, just destroy it
        else
        {
            Debug.LogWarning(toReturn.name + " was returned to a pool it wasn't spawned from! Destroying.");
            Destroy(toReturn);
        }
    }
}

// a component that simply identifies the pool that a GameObject came from
public class PooledObject : MonoBehaviour
{
    public SimpleObjectPool pool;
}
```

### Game difficulty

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

### The continuous scrolling Background

The background is composed of a **Quad**, it is a a 3D GameObject that represents flat surfaces in Unity (a **Plane** could have been an alternative alternative).

The Texture/Image associated to the **Background** is set to *Repeat Wrap Mode* which mean the texture will be tiling on the **Quad**. This mode will make the texture repeat itself infinitely if the size of the quad increases or if the offset changes. Here, the offset is incremented to shift the Texture to the left in order to animate the Background.

```c#
void Update()
    {
        material.mainTextureOffset += offset * Time.deltaTime;
    }
```

Tiling in somehow tricky for custom images as the left and right bounds must be the same so the that the shift gives the illusion that the BackGround is an infinite. The final result is a scrolling repeating background that is actually static.

[Back to contents](#Contents)

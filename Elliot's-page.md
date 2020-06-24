To not write with someone on the home page

### The most important files of the arcade game projects

#### Bird.cs 

The *Bird.cs* is the script of the **Fish GameObject**. Everything related to game commands and the collisions with the floating Objects are on this file.

##### Command

```C#

private void Update()
{
    switch (stateControllerScript.currentState)
    {
        case StateController.State.Playing:
            if (Input.GetKey(KeyCode.Space)) // Single command of the Arcade game
            {
                Jump();
            }
            break;
}

private void Jump()
{
    birdrigidbody2D.velocity = Vector2.up * JUMP_AMOUNT;
    // exertion of upward force 
}
```

##### Collision

```C#
private void OnTriggerEnter2D(Collider2D col)
{
    if (col.gameObject.CompareTag("SpeedRing"))
    {
        stateControllerScript.currentState = StateController.State.WaitingAnswer;
        // SpeedRing corresponds to the "Shell" in the game and is one of the power-ups.
        // If Fish collides with it a question pops up and and the game "State" becomes "WaitingAnswer
    }
    ...
}
```

#### Boat.cs 

The *Boat.cs* is the **Boat GameObject**'s script. It controls the relative speed of the **Boat** with respect to the **Fish**.

```C#
private void Update()
{
    switch (stateControllerScript.currentState)
    {
        case StateController.State.Playing:
            relativeSpeedOfBoatWrtFish = boatSpeed - Level.GetInstance().birdSpeed;
            // Compare the speed of the boat and the fish
            Move(relativeSpeedOfBoatWrtFish);
            break;
    }
}

private void Move(float speed)
{
    boatRigidBody2D.velocity = Vector2.right * speed;
    // exertion of forward force 
}
```

#### Level.cs 

The *Level.cs* handles the spawning of the Ground (```Reef```), the  power-ups (```SpeedRing``` and ```QuestionBlob```)  and the obstacles (```Obstacles```). Use this file control the difficulty of the game or the **Fish** speed.


##### Difficulty

The game designer doesn't change the difficulty of the quiz game as the questions are written by the teacher. However you can control the level of the game by changing the frequency of appearance of the power-ups. For instance, spawning less ```Obstacles``` will make the game easier.

```C#
private void HandleFloatingObjectSpawning() {
        if (0f <= randomSelector && randomSelector < 0.70f) // The obstacles are spawned 70% of the time 
        {
            HandleObstacles.CreateGarbage(garbageList);
        }
        else if (0.70f <= randomSelector && randomSelector < 0.95f) //  The "Speed ring" (easy question) should be spawned 25% of the time 
        {
            HandleSpeedRing.CreateSpeedRing(MyGlobals.SPAWN_X_POSITION + birdScript.transform.position.x, speedRingList);
        }
        ...
   }
```

##### Fish speed

```C#
    public float birdSpeed;
```

#### StateController.cs 

The whole game is based of state transition. All the ```GameObject``` behaviour are controlled with the different ```currentState``` variable. Before calling or modifying any ```Object``` property within another script try to update the ```currentState``` first.

```C#
public class StateController : MonoBehaviour
{
    public enum State
    {
        WaitingToStart,
        Playing,
        WaitingAnswer,
        Dead,
        Won
    }

    public State currentState;

    private void Awake()
    {
        currentState = State.WaitingToStart; // Fist state of the game
    }

```

#### QuizGameController.cs 

The *QuizGameController.cs* is the script that controls the quiz game.

#####  public void AnswerButtonClicked(bool isCorrect)

This methods updates the ```StateController.currentState```, the ```Level.birdSpeed``` and the ```playerScore```  using the player answers.

```C#
public void AnswerButtonClicked(bool isCorrect)
{
   if (isCorrect) // The answer is correct 
   {
      playerScore += MyGlobals.POINTS_EASY_QUESTION; 
      levelScript.birdSpeed += MyGlobals.SPEED_RING_BOOST;
   }
   else // The answer is wrong 
   {
      stateControllerScript.currentState = StateController.State.Dead;
   }
}
```

#### ButtonHandler.cs 

Controls all the **Buttons** functionalities.  You should rather create a new method for your button in this script instead of creating a file if you want to add a new **Button** to the game.

## Spawning new GameObjects

Object Spawning is one of the most important feature and subject of the game. If you wish to spawn new object I would recommend to look at [Object Spawning](https://github.com/ej3517/DeeperThanBlue/wiki/Home/#Object-Spawning) in the Arcade Game section of the Home page (warning : the link is unstable so you might end up in the wrong section of the  [Home page](https://github.com/ej3517/DeeperThanBlue/wiki/Home)).


To not write with someone on the home page

### The most important files of the arcade game projects

#### Bird.cs 

The *Bird.cs* is the script of the **Fish GameObject**. Everything related to game commands and the collisions with the floating Objects are on this file.

##### Command

```C#
private void Jump()
    {
        birdrigidbody2D.velocity = Vector2.up * JUMP_AMOUNT;
    }
```

##### Collision

```C#
private void OnTriggerEnter2D(Collider2D col)
    {
        if (col.gameObject.CompareTag("SpeedRing"))
        {
            stateControllerScript.currentState = StateController.State.WaitingAnswer;
            /* SpeedRing corresponds to the "Shell" in the game and is one of the power-ups.
             If Fish collides with it a question pops up and and the game "State" becomes "WaitingAnswer */
        }
        else if (col.gameObject.CompareTag("QuestionBlob"))
        {
            stateControllerScript.currentState = StateController.State.WaitingAnswer;
        }
        else if (col.gameObject.CompareTag("Reef"))
        {
            Jump();
        }
        else if (col.gameObject.CompareTag("Obstacles"))
        {
            levelScript.birdSpeed -= MyGlobals.SPEED_OBSTACLE_REDUCTION;
        }
        else if (col.gameObject.CompareTag("Boat"))
        {
            stateControllerScript.currentState = StateController.State.Dead;
        }
```

#### Boat.cs 
#### Level.cs 
#### StateController.cs 
#### QuizGameController.cs 
#### ButtonHandler.cs 

hello

## Spawning new GameObjects


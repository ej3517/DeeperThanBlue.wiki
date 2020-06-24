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
            if (Input.GetKey(KeyCode.Space)) // Single command of the game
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
    else if (col.gameObject.CompareTag("QuestionBlob"))
    {
        stateControllerScript.currentState = StateController.State.WaitingAnswer;
        // SpeedRing corresponds to the "Shell" in the game and is one of the power-ups.
        // If Fish collides with it a question pops up and and the game "State" becomes "WaitingAnswer
    }
    else if (col.gameObject.CompareTag("Reef"))
    {
        Jump();
        // Reef corresponds to the ground in the game.
        // If "Fish" jumps when it collides with the "Reef" otherwise it would go through it.
    }
    else if (col.gameObject.CompareTag("Obstacles"))
    {
        levelScript.birdSpeed -= MyGlobals.SPEED_OBSTACLE_REDUCTION;
        // "Obstacles" corresponds to the Trash in the game.  The "Fish" slows down when it hits one.
    }
    else if (col.gameObject.CompareTag("Boat"))
    {
        stateControllerScript.currentState = StateController.State.Dead;
        // If "Fish" is caught the Fishing net or the boat the game "State" becomes "Dead" and it is Game Over.
    }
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
        else // The "Question Blob" (hard question) are spawned 5% of the time 
        {
            HandleQuestionBlob.SpawnQuestion(height/2 , MyGlobals.SPAWN_X_POSITION, questionBlobList);
        }
   }
```

##### Fish speed

```C#
    public float birdSpeed;
```

#### StateController.cs 
#### QuizGameController.cs 
#### ButtonHandler.cs 

## Spawning new GameObjects


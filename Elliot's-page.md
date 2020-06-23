To not write with someone on the home page

# Advices to add features to the Arcade Game

## How to connect GameObject together

This section does not aim to explain how the Unity Software works but rather to describe and explain where we wasted the most time. GameObjects connections are the essence Game design, they continuously call each other throughout the game to create a scene. However, coding games is different than traditional programming and calling an Object can become tricky if you don't know how to do it. There are different options to do it and we are going to explain them with examples.

### FindObjectOfType method

```C#
public class QuizGameController : MonoBehaviour
{
   private DataController dataController;

   private void Start()
   {
      dataController = FindObjectOfType<DataController>();
   }
}
```

The **QuizGameController** is the GameObject that updates the questions and add the answer buttons to the answer panel during the game. Here we are calling the **DataController** which contains all the data fetched at the beginning of the game.
However the **GameObject.FindObjectOfType** is more of a scene wide search and isn't the optimal way of getting an GameObject. Here we are sure that the **DataController** is in the game as it is initialised when the  game starts in the **Login scene**. This method should only be used as a last resort as it risks to crash the game if the GameObject you are looking for is not found.

### GetComponent 

The GetComponent<LevelManager>() is a local call. Whatever file is making this call will only search the GameObject that it is attached to. So in the inspector, the file will only search other things in the same inspector window. Such as Mesh Renderer, Mesh Filter, Etc. Or that objects children. I believe there is a separate call for this, though.

### Use the Unity Engine wisely

## The most important files of the arcade game projects

### Fish.cs 
### Boat.cs 
### Level.cs 
### StateController.cs 
### QuizGameController.cs 
### ButtonHandler.cs 

## The correct procedure to spawn GameObjetcs during the game

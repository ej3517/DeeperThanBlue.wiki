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

### GetComponent 

### Use the Unity Engine wisely

## The most important files of the arcade game projects

### Fish.cs 
### Boat.cs 
### Level.cs 
### StateController.cs 
### QuizGameController.cs 
### ButtonHandler.cs 

## The correct procedure to spawn GameObjetcs during the game

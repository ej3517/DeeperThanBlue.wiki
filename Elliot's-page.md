To not write with someone on the home page

# Advices to add features to the Arcade Game

## How to connect Objects together

This section does not aim to explain how the Unity Software works but rather to describe and explain where we wasted the most time. Objects are the essence Game design, they continuously call each other and you often want to change their property using another Object script. However, coding games is different than traditional programming and calling and modifying an Object property can become tricky if you don't know how to do it. There are different options to do it and we are going to explain them with examples.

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
However the **GameObject.FindObjectOfType** is more of a scene wide search and isn't the optimal way of getting an GameObject. Here we can use it because we are sure that the **DataController** is in the **Game scene** because it is initialised when the  game starts in the **Login scene**. This method should only be used as a last resort as it risks to crash the game if the GameObject you are looking for is not found.

### GetComponent 

```C#
public class QuizGameController : MonoBehaviour
{
   private StateController stateControllerScript;

   private void Start()
   {
      stateControllerScript = GameObject.Find("StateController").GetComponent<StateController>();
   }
}
```

The GetComponent<LevelManager>() is a local call. Whatever file is making this call will only search the GameObject that it is attached to. So in the inspector, the file will only search other things in the same inspector window. Or that objects children. Yet it is a safest option to call a GameObject it also gives a lot of restriction on the Objects.

### Use the Unity Engine

The Unity software is a very powerful tool and you often don't need any line of code to control your GameObjects. The easiest way to call and modify a GameObject is to declare a public global variable in the script and then to drag and drop the GameObject desired in the **Inspector** in Unity.

```C#
public class QuizGameController : MonoBehaviour
{
   public Level levelScript;
}
```

![Drag and drop Object](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/drag_drop_object.png)

Here we declared the **levelScript** variable within the **QuizGameController** script. The public variable then appears in the QuizGameController Inspector and we just to drop the **Level** GameObject to make the connection.

## The most important files of the arcade game projects

### Fish.cs 
### Boat.cs 
### Level.cs 
### StateController.cs 
### QuizGameController.cs 
### ButtonHandler.cs 

hello

## Spawning new GameObjects


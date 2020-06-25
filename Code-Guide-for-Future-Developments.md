# Code Guide

In this page, future developers can find a basic guide through our code. The goal is to help you find what you might be looking for and ways we might think it could be improved our implementation. 

To do this we will show which folders contain what part of the code and how they might be dependent on other scripts. 

[Return to the home page](https://github.com/ej3517/DeeperThanBlue/wiki)

## Main Repo Tree

 * Repo
   * Main Game
     * [Cloudant Interface](#cloudant-interface)
     * [Managing objects](#arcade-game)
     * [Modifying the Coding challenge](#Coding-Challenge)
   * [Multiplayer scripts](#Multiplayer-Scripts)

   * [IBM Watson Api](#Watson-Python-Scripts)

   * Web App - Teacher Platform 
     * [IBM Cloud Foundry Files](#IBM-Cloud-Foundry-Files)
     * Server
     * Configs 


## Web App 

### IBM Cloud Foundry Files
The IBM Cloud Foundry files hold the required information for the application to be pushed to the IBM Cloud Server. Future developers can find a great tutorial by IBM Cloud [here](https://cloud.ibm.com/docs/cloud-foundry/getting-started.html). 

The current Manifest.yml in TeacherPlat folder will need to be replaced such that: 

```yaml
---
applications:
 - name: AppName
   random-route: true
   memory: 256M
```
The maximum memory allowed for the Lite Cloud Foundry version is 256Mb - same size used in our application. 

### Setting up the Node.js Application

Our Web App was built with a Node.js server run with Cloud Foundry. When setting up a new server, several procedures need to be done such as - installing dependencies, building libraries such as the Tailwind CSS, etc... The original project was forked from an [IBM Tutorial](https://github.com/IBM-Cloud/get-started-node) and we highly recommend to fork their repo if you look to develop a similar app from scratch. 

Otherwise, when cloning our repo, you should make sure you have the ```npm``` command line installed and use the following commands:

1. ```npm install``` - it will install all the dependencies required to operate the server locally. 
2. ```npm build:css``` - it will build the Tailwind CSS library locally
3. To run the server on local host you will just need to run ```npm start```

If you followed the previous [tutorial](https://cloud.ibm.com/docs/cloud-foundry/getting-started.html) correctly and you don't aim to test your server with localhost, you can just push the application to the cloud server from IBM. 


### Cloudant setup 

The reasoning to choose Cloudant was explained in the [homepage](https://github.com/ej3517/DeeperThanBlue/wiki). 

However, access to the database might be limited as the repo evolves. The only used Cloudant credential in the current repo has a Manager Access level, but it will be phased out as more secure measures to ensure users privacy are taken. 

If you wish to read data from the database, this will be allowed so far. To do it, just copy paste the following JSON key into a file in TeacherPlat folder called ```vcap-local.json```. This will give you reading rights from the database. Or you can create your own database from scratch and attach it to this project. 

```json
{
  "apikey": "l___d9Xyos-tvaiAGb3TFJ0F5E1VL3m7xJq0J3BSlkwv",
  "host": "5a395d49-fbe3-4d7d-a999-29a1463932f1-bluemix.cloudantnosqldb.appdomain.cloud",
  "iam_apikey_description": "Auto-generated for key e9c02af3-bc61-417d-83f6-95b349bc09a0",
  "iam_apikey_name": "ReaderForAll",
  "iam_role_crn": "crn:v1:bluemix:public:iam::::serviceRole:Reader",
  "iam_serviceid_crn": "crn:v1:bluemix:public:iam-identity::a/699a344dfe0b48689a9b287bbd4a14b6::serviceid:ServiceId-2e8fdaf4-2374-45b7-8977-c02bd6d91623",
  "password": "61ea763f4c23474b6328259df24ff74e6aa82ff15491aed83e9da9ab99a32585",
  "port": 443,
  "url": "https://5a395d49-fbe3-4d7d-a999-29a1463932f1-bluemix:61ea763f4c23474b6328259df24ff74e6aa82ff15491aed83e9da9ab99a32585@5a395d49-fbe3-4d7d-a999-29a1463932f1-bluemix.cloudantnosqldb.appdomain.cloud",
  "username": "5a395d49-fbe3-4d7d-a999-29a1463932f1-bluemix"
}
```
<img src="https://github.com/ej3517/DeeperThanBlue/blob/master/Images/Cloudant.png" width="1000">

## Arcade Game

### How to connect Objects together

This section does not aim to explain how **Unity** works but rather to describe and explain where we spent the most time. **Objects** are the essence of the game design, they continuously call and modify each other. You often want to change their property using other Objects script. However, coding games requires some specific skills and linking references become tricky if you don't know how to do it. Here are the different options to do it.

#### ```GameObject.FindObjectOfType()``` and ```GameObject.Find()``` method 

```C#
public class QuizGameController : MonoBehaviour
{
   private DataController dataController;

   private void Start()
   {
      dataController = GameObject.FindObjectOfType<DataController>();
   }
}
```
The ```GameObject.FindObjectOfType<type>()``` returns the Object that matches the specified ```type```. It returns ```null``` if no Object matches the type.

In this example the **QuizGameController** updates the questions and answers buttons during the game. Here we are referring to the **DataController** which contains all the data fetched at the beginning of the game.
```GameObject.FindObjectOfType()``` is more of a scene wide search and isn't the optimal way of getting an GameObject. It should only be used as a last resort as it returns ```null``` if no Object matches the type and may crash the entire game. We are here in a specific situation where the app must start at the **Login scene** where the DataController is initialised and stored for the rest of the game so we are certain to find in **Game scene**.

The ```GameObject.Find( str name )``` method finds a GameObject by ```name``` in the scene and and returns it. It returns ```null``` if no Object matches the type.

#### ```GameObject.GetComponent()``` 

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

The ```GameObject.GetComponent<type>()``` returns the component of type ```type``` if the game object has one attached, null if it doesn't.
It is a local call where the file making the call will only search for the GameObject that it is attached to. Therefore it will only look for Objects in the same inspector window or for Objects children. Yet it is a safer option than ```GameObject.Find()``` it also gives a lot of restriction on the Objects you can call.

#### Use the Unity Engine

The Unity software is a very powerful tool and not using it would be a mistake. You can often replace 15 lines of code in your editor with a single click in Unity. The easiest way to actually call and modify a GameObject is to declare a public global variable in the script and then to drag and drop the desired GameObject **Inspector**.

```C#
public class QuizGameController : MonoBehaviour
{
   public Level levelScript;
}
```

![Drag and drop Object](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/drag_drop_object.png)

Here we declared the **levelScript** variable within the **QuizGameController** script. The public variable then appears in the QuizGameController Inspector and dragging and dropping the **Level** GameObject automatically makes the connection.

### The most important files of the arcade game projects

#### Bird.cs 

The *Bird.cs* is the script of the **Fish GameObject**. Everything related to game commands and the collisions with the floating Objects are on this file.

##### Command

The **Fish** is given a ```RigidBody2D``` which places it under the control of the physics engine. You can move the **Fish** if you exert physical forces and modify its ```RigidBody2D.velocity```.
.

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

Every GameObject can be tagged in Unity with a string ```name```. When an 2 Objects ```Collider2D.gameObject.CompareTag(tagName)``` compare ```name``` and ```tagName```.

```C#
private void OnTriggerEnter2D(Collider2D col)
{
    if (col.gameObject.CompareTag("SpeedRing"))
    {
        stateControllerScript.currentState = StateController.State.WaitingAnswer;
        // SpeedRing corresponds to the "Shell" in the game and is one of the power-ups.
        // If Fish collides with it a question pops up and and the game StateController.currentState becomes StateController.State.WaitingAnswer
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

The whole game is based of ```StateController.currentState``` value. In OOP, abstraction is essential and hides all but the relevant data about an object in order to reduce complexity and increase efficiency. 

The **StateController** is a GameObject that has the **Level*, the **Bird** and the  **Boat** as children. It aims reduce the mutual call between these Objects  and controls them with the single public variable ```StateController.currentState```. 

The best way to add a new feature to the game would be to create a new ```StateController.State.NewState``` and to update the other GameObjects accordingly with the ```StateController.currentState```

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

The *QuizGameController.cs* is the script that controls the quiz game. You should focus on this file if you want to add new feature to the quiz game.

#####  public void AnswerButtonClicked(bool isCorrect)

This methods updates the ```StateController.currentState```, the ```Level.birdSpeed``` and the ```playerScore```  using the player answers. It is calls when the player clicks on one of the **Answer Button**.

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

Controls all the **Buttons** functionalities.  Use this file to create a new button.

```C#
public void PlayButton()
    {
        Loader.Load(Loader.Scene.GameScene); // Loads the GameScene
    }
```

### Spawning new GameObjects

Object Spawning is one of the most important feature and subject of the game. If you wish to spawn new object I would recommend to look at [Object Spawning](https://github.com/ej3517/DeeperThanBlue/wiki/Home/#Object-Spawning) in the Arcade Game section of the Home page (warning : the link is unstable so you might end up in the wrong section of the  [Home page](https://github.com/ej3517/DeeperThanBlue/wiki/Home)).


## Coding Challenge
There are three main parts of the backend of the coding challenge. The coding blocks and how they work, the game area, and the memory and program management.
### GameAreaGrid.cs
This is the core of the game. The class will create the map onto the canvas for the player to see. This is done by converting the map which is written with characters into a two-dimensional array of structs. The structs keep track of the transforms for each cell and what type of cell it is. 
```C#
private struct GridStruct
{
    public Type type;
    public Transform grid;
    public Transform content;
};
```
The class also keeps track of the fish position and direction. 

To do any operation you would need to call the CodingAreaInstruction function with the instruction type as the argument. To add new behavior for example to pick up items, you would have to add a new instruction to the enum and create an implementation of it inside the function. 

### CodingArea.cs
This class keeps track of the execution of the program the player creates. When the start button is pressed, it runs the ButtonStart function. This will first check if it is a valid build. If it succeeds it will then start traversing the start-block which it has a reference to.

The coding area also keeps track of the variables that are available to the player. The blocks can access these by using the GetVar and SetVar functions. Currently, the values are limited to be between 0 and 99. This can easily be changed in the SetVar function if necessary. 

The CodingArea class also keeps track of the return stack. This is used for blocks with scopes. These will add their position to the stack so that when a block has no block underneath to call, it will return back to that same location. If the stack is empty it will have to return back to the start. 
```C#
public void AddReturn(Transform t)
{
    scopeReturns.Push(t);
}

public Transform PopReturn()
{
    if (scopeReturns.Count > 0)
        return scopeReturns.Pop();
    else
        throw new Exception();
}
```
It is also worth mentioning that the CodingArea script is linked very closely to the StartButton object, as it uses this object as a kind of connection between the blocks and the backend.  

### How to add new blocks (Blocks.cs)
The easiest way to create new blocks is to modify a copy of one of the old ones. All the blocks inherit from the Blocks class and would all need to have their own implementation of the traverse function. The block function also has a lot of functions that can be overloaded to customise the behavior of the block.  An example of this is for example BlockRays(bool). This will make it possible to make certain parts of your new block interactable. 

If you want to make a block with a scope you would need sure to override the GetSizeHeigthBelow and the BroadcastSize, so that the two functions include the size of the scope as well, and also the SetBelow, so that you would be able to choose to either add the next block into the scope or after. 

The block class also contains a few helper functions, for example, the GetDDVar which takes in the dropdown menu transform as an argument, and returns the string which is currently selected. 

## Multiplayer Scripts
The scrips in this folder are based on the unity networking tutorials created by [Tom Weiland](https://www.youtube.com/playlist?list=PLXkn83W0QkfnqsK8I0RAz5AbUxfg3bOQ5). The scripts are not used in the current version of the game based on [recommendations from McNamara](https://github.com/ej3517/DeeperThanBlue/wiki#meeting-2-with-jon-mcnamara). The folder contains both the client and server-side. A UDP connection is used to transmit the player's position from the server to all players. The player rotation is sent from the client to the server so that the server can then forward the rotation to all other clients. The reason to do it this way is to make sure there is no cheating involved where players can just send their position to the server. The rotation is controlled by the player as there is no big advantage of having the server control the rotation, as well as the user, could experience a slight lag with their mouse movements. A TCP connection is also created to transmit more important data such as login details. 


## Watson Python Scripts
The folder with Watson Python scripts was created to try out the Watson APIs in an easy environment. There are three separate APIs tested. The first one being the tone analyser. That will take the text and return a JSON with the tone for each line as well as for the text as a whole. The scripts will print the output to the console in a neater format. The image recognition does the same but takes an URL to an image instead. The last script is the natural language understanding. This is almost the same as the tone analyser, except for that it is more advanced with a few more parameters returned. The Watson services used here were never added to the current version of the game, but could potentially be added to a later version.

```Python
def toneAnalyser(text, server='https://api.eu-gb.tone-analyzer.watson.cloud.ibm.com'):
    TONE_API_KEY = os.getenv('TONEANALYSERAPI')
    tone_analyser = ToneAnalyzerV3(version='2020-04-27',authenticator=IAMAuthenticator(TONE_API_KEY))
    tone_analyser.set_service_url(server)
    tone_analysis = tone_analyser.tone( {'text': text}, content_type='application/json').get_result()
    
    documentTone = [(i["tone_name"],i["score"]) for i in tone_analysis["document_tone"]["tones"]]
    #sentenceTone = tone_analysis["sentences_tone"]  # Returns the tone for each sentence
   
    def sortTones(lst):
        lst.sort(key = lambda x: x[1], reverse=True)  
        return lst
    return sortTones(documentTone)

```
The function fetches the API key from the enviroment file. It will then create an instance of the ToneAnalyzer which is a part of the IBM Watson python package.

The folder also contains a very simple batch script to install the required pip packages on windows.



## Cloudant Interface 

Cloudant has mentioned in the the homepage has a great HTTP REST API interface. This was one of the main reasons why we chose it as our database. 

One of its advantages is one can make the basic CRUD requests - Create, read, update, delete - with simple HTTP requests. To do this in the game, we had to create our own container which performs these operations - ```CloudantInterface.cs```.  

```C# 
 using System.Net.Http;  
 using System.Net;
 using System.Net.Http.Headers;

 public class Interface {
        
        // Cloudant Interface constructor which requires the System.Net.Http container
        private static readonly HttpClient client;  
        static Interface ()
        {
            client = new HttpClient(); 
        }

        // Custom function to make Http request
        public async Type<T> functionName() {
     
        }
 }
```

As seen above, the Interface class, which is in the ```CloudantInterface``` container, will hold every function required to make the requests wherever needed throughout the code. This class should only be instantiated once, at the start of the game as we did in ```DataController.cs``` where most data of the game is managed. This can be easily instantiated with:
```C# 
public Interface interfaceLink = new Interface();
```
Because, these requests response time depends on the internet connection speed and the Cloud Database, they are made asynchronously and can only be called in asynchronously run scripts as ```DataController.cs```. 

To make use of the HTTP REST API, we encourage a reading of the [Cloudant Docs](https://cloud.ibm.com/docs/Cloudant?topic=Cloudant-api-reference-overview). Testing was done using the ```curl``` command line at the terminal. 

To make a successful request to the database, you will require an authorisation token which is sent in the Authentication Header as seen in one example function. 

```C# 
 public async Task<string> GetLeaderboard(string module = null, string school = null) {
        
            // Set boolean logic
            bool hasModule = true, hasSchool = true;  
           
            if (module == null) hasModule = false;
            if (school == null) hasSchool = false; 
    
            string payload = ""; 

            // Set header authorization 
            client.DefaultRequestHeaders.Accept.Clear();
            //client.DefaultRequestHeaders.Accept.Add(new System.Net.Http.MediaTypeWithQualityHeaderValue("application/json"));
            client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Basic", "AuthenticationValue");
            client.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));//ACCEPT header

            // Get every module data score or not
            if (hasModule & hasSchool)
            {
                payload = "{\"selector\":{\"type\":{\"$eq\":\"user\"},\"school\":{\"$eq\":\"" + school +  "\"},\"classTag\":{\"$elemMatch\":{\"$eq\":\"" + module +  "\"}}},\"fields\":[\"score\",\"_id\",\"classTag\"]}";
            } else if (!hasModule & hasSchool) 
            {
                payload = "{\"selector\":{\"type\":{\"$eq\":\"user\"},\"school\":{\"$eq\":\"" + school +  "\"}},\"fields\":[\"score\",\"_id\"]}";
            } else if (hasModule & !hasSchool) 
            {
                payload = "{\"selector\":{\"type\":{\"$eq\":\"user\"},\"classTag\":{\"$eq\":\"" + module +  "\"}},\"fields\":[\"score\",\"_id\"]}";
            } else if (!hasSchool & !hasModule) 
            {
                payload = "{\"selector\":{\"type\":{\"$eq\":\"user\"}},\"fields\":[\"score\",\"_id\"]}";
            }


            // Feed it as content
            HttpContent content = new StringContent(payload, Encoding.UTF8, "application/json");

            // Call asynchronous network methods in a try/catch block to handle exceptions.
            try	
            {
                HttpResponseMessage response = await client.PostAsync("https://5a395d49-fbe3-4d7d-a999-29a1463932f1-bluemix.cloudant.com/mydb/_find", content);
                response.EnsureSuccessStatusCode();
                string responseBody = await response.Content.ReadAsStringAsync();
                return responseBody; 
            }
            catch(HttpRequestException e)
            {
                Debug.Log("\nException Caught!");	
                Debug.Log("Message : " + e.Message);
                return ("Error is:" +e.Message).ToString();
            }
        }
``` 

The AuthenticationValue string to be sent is a BASIC token produced by using a Python script. A tutorial on how to produce this authorization token can be found [here](https://cloud.ibm.com/docs/Cloudant?topic=Cloudant-authorized-curl-acurl-). 



Welcome to the DeeperThanBlue wiki!

This page host the pitch, and directs you to all the project documentation.

# Contents

1. [Introduction](#Introduction)
2. [Idea development](#Idea-development)
   1. [Idea 1](#Idea-1)
   2. [Idea 2](#Idea-2)
   3. [Idea 3](#Idea-3)
   4. [Comparison of initial ideas](#Comparison-of-initial-ideas)
   5. [Final idea development](#Final-idea-development)
3. [Final solution implementation and build](#Final-solution-implementation-and-build)
   1. [Website and Backend](#Website-and-Backend)
   2. [Data Controller](#Data-Controller)
   3. [Arcade game](#Arcade-game)
   4. [Coding game](#Coding-game)
   5. [Profile and leaderboard](#Profile-and-leaderboard)
4. [Ethical and sustainability report](#Ethical-and-sustainability-report)
5. [Record of meeting](#Record-of-meeting)
6. [Record of testing](#Record-of-testing)
7. [Conclusion](#Conclusion) 
8. [Sources](#Sources)


# Introduction
As a project started in the midst of a quarantine due to COVID-19, we realised the lack of unique methods in which teachers could interact with their students. The inspiration for the project was a final product where students could play a game while actively learning from source material which can be selected by the teacher. While the quarantine caused by COVID-19 is a temporary situation there are many other examples where products such as the one we aimed of developing would be useful. Many countries with large rural areas such as India report a relatively low literacy rate compared to other countries, mainly due to lack of schools and transportation infrastructure. Hence, a less costly solution in the form of online education can be used. Finally, the current market exhibits a large sector for online education given the explosive rise of internet in rural areas of countries such as India. Given these advantageous prerequisites we decided to go forth and develop our idea into a product. The following documentation will provide information on the product and insight on certain design choices from which we had to choose from.
<br />

**Additional Resources:**

* **An in-depth description and guide for future developments of the code can be found here:**
[Code guide for future developments](https://github.com/ej3517/DeeperThanBlue/wiki/Code-Guide-for-Future-Developments). 

# Idea development

## Idea 1 

#### Open world
<br />

![Image_1](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/idea1.png)


## Idea 2 

#### Phone Game
<br />

![Arcade Game Story Line](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/Arcade-Game-Story-Line.gif)

## Idea 3 

#### Open world learning resource:

A large open world map where students interact with Watson who will guide them to questions for them to complete. The questions will be placed around the map. The teacher can write down the questions or tasks and specify what kind of format they prefer, e.g. Multiple choice or text answers. Potentially also add questions that could be answered in groups. 
If multiple players, Watson may you go and help someone else answer a question you have answered before or you have been able to answer similar questions. Also, a possibility for Watson to help by analysing the tone of the reply to make sure it comes across as clear and friendly.

The aim is to use Watson as a kind of friendly helper to encourage and guide the students through their homework set by the teacher. If multiplayer is possible it will also there to help the students in how they communicate when trying to assist each other. 
 
IBM APIs:
* Watson assistant
* Natural Language Understanding
* API connect
* Personality Insite?
* Natural Language Classifier?

Other APIs:
* Weather API
* Natural Language generation API (IBM third party)
* Microsoft Teams API?

## Comparison of initial ideas

|**Idea #**|**Advantages**|**Disadvantages**|
|:------:|:------:|:------:|
|**1**| Engaging and varied to play| Ambitious to pursue given the timeframe, theme too specific for KS2 curriculum|
|**2**|Easy to play, teachers can monitor|Maybe too simple to play so might get repetitive|
|**3**|Useful for teachers to monitor, multiplayer (like Minecraft) so more fun for students|Not straight-forward to play|

Based on the comparisons, the arcade game (idea 2) looks like the option most suited to our brief. The problem highlighted (too simple to play) can be solved with further discussion and development.

## Final idea development

Based on discussions with our supervisor, the game could include the following:
1. Add coding game: teach coding concepts suitable for children, taking inspiration from block-based programming languages like [Scratch](https://scratch.mit.edu/).
2. Include a leaderboards: promoting healthy competition to make the game more engaging for students as well as promoting them to answer questions to the best of their abilities.
3. Teacher and student profiles: An interface where teachers can add questions themselves and monitor progress of individual students over time. Arrange a way for teachers to be able to create separate question banks differentiated by subject. This fits the brief even better since there is the scope for the game to comply with the entire key stage 2 curriculum rather than just a few subjects.

[Back to top](#Contents)

# Final solution implementation and build

## Website and Backend 

The website for this application served the important purpose of providing a platform for the teachers to submit new material which will be accessed by the students in the game and offer feedback on their performance and participation. 
The most pressing decisions focused on:

1.	The hosting of the server and which platform would suit it better. 
2.	The front-end development and CSS framework 
3.	The database to use and its advantages on the mission intended
4. 	The backend programming language 

#### Hosting 

The hosting of the website was decided to be done with IBM Cloud Foundry. The main reasoning is that high growth applications will require dynamic servers which can allocate more cpu power as the application grows in popularity. 
In addition to this, IBM Cloud Foundry is built to work with Node.Js, an asynchronous event driven runtime which is widely used to build scalable network applications. 

Lastly, the IBM Cloud platform offers a great number of resources such as data analytics and databases which integrate easily with IBM Cloud Foundry and make the hosting of a fully application much easier. 

#### Tailwind CSS vs Bootstrap 

Another decision considered the front-end framework to use for the website. The natural solution seemed to be Bootstrap as it has been the most popular and widely used framework in the previous years. 

However, Tailwind CSS is a much lighter framework which its modular CSS attributes can be more easily added to the html script. This meant that time could be saved on the front end and more features could be added to the functionality of the website. 

#### Database
The database was a big decision to make. In our application, the complexity of data is fairly simple and our priorities were:
1.	Easy migration properties; 
2.	Easy CRUD methods which facilitate the integration into the Unity game. 
3.	Ability to change data structure efficiently and without a large implementation cost. 
4.	Availability of libraries in JavaScript to interface the DB with Node.Js. 

This meant that a SQL database was not required as the structure of data is fairly simple - mainly creating different documents for -> Teachers, students, questions, modules. And we opted to use a document oriented database. 
Document oriented databases are not only simpler than traditional SQL, but they also commonly store JSON files which are widely used in a lot of different languages. This meant whichever data we stored could be changed as the application grows and functionalities are not defined yet. 

This decision proved right and useful when a different method for score counting was implemented later on the project which was greatly facilitated by the database architecture used. 
The main database which at first seemed to follow our requirements was MongoDB. A widely popular NoSQL document oriented database. In addition to the architecture, MongoDB has a lot of support online and can be incorporated as an IBM Cloud resource. 

Nevertheless, our team decided to choose Cloudant. Cloudant has a similar NoSQL document oriented architecture as MongoDB. In addition to this, it was built with the open-source Apache CouchDB. This means that it is a particularly reliable database which uses replication throughout different database centres to ensure data will not be lost or corrupted. 

Another great feature of Cloudant is its REST HTTP API. This means Cloudant can be used as a serverless database, processing data CRUD requests directly at the database location. This facilitated the game development as new highscores and queries from the player would not require any server request. One can visualise the application structure in the image below. 

<img src="https://github.com/ej3517/DeeperThanBlue/blob/master/Images/appstruct.png" width="500">

#### Backend programming language - Node.js 

Another decision taken was the language and asynchronous event driven runtime chosen to program the server. 

The final decision was to program the server on JavaScript with the Node.js runtime. JavaScript is a very powerful language with a large online community and fast execution. In addition to this, Cloudant, the database chosen for our application, has a JavaScript library which meant it was easier to integrate in our server. 

Lastly, JavaScript was also used in the front-end where we used EJS - embedded JavaScript - to add functionality and dynamic to the HTML front-end. Programming both the front-end and back-end in the same programming language was essential to speed up the development stage of our application. 

#### Teacher Platform

The teacher platform will be the central place in which the teacher or supervisor will be able to submit new questions for their students as well as keeping track of the students engagement.  

![Form for teacher](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/formBasis.png)

After submission, the teacher can head to the questions report and track the most hard working students from the class as well as the number of times each students participates in the game. 

The management of this data is done with a local MongoDB framework database and a javascript local run server. At this stage, this local management approach is the easiest and most reliable to implement, however it is important to note a final solution would very likely host the servers on a Cloud based platform. 

The link between the Unity Game and the local database will be made through an HTTP request to the 

[Back to top](#Contents)

## Data Controller

The game requires to be connected with the Cloudant Database in some way. It is from the Cloudant Database that the game will fetch the username details such as its school, modules signed up to and corresponding highscore. As a summary, the game will need to fetch: 

  * Classes and modules to which the user is signed up to; 
  * Questions and corresponding answers for each of these modules; 
  * Scores from other players signed up to this modules so that it can fill leaderboard.

Fetching this data as it is required would be unpractical as it would require the user to have constant access to a Wifi connection as well as it would cause an overhead at the database server. To solve this problem, all required data is fetched from the Cloud database after the login. This is done in three steps as the bullet points above. First, fetch the data corresponding to the user, then the questions for the user and, lastly, fetch the scores of other students signed up to the modules being played. 

This process is handled by the ```DataController.cs``` script. 

```C# 
// Creates a new Interface Object defined in the CloudantInterface container
interfaceLink = new Interface();
// Gets JSON string from the queried Cloudant data
var classesJson = await interfaceLink.GetSignUpClasses(gameUser); 
// Converts JSON string to C# object used throughout the game 
UserSpecs specs = JsonConvert.DeserializeObject<UserSpecs>(classesJson);
``` 

Because Cloudant returns a list of JSON data which needs to be converted to another object type, each JSON string conversion will require several a child object for every query. In this case:
> UserSpecs

> > StudyItem

> > > _id

> > > email

> > > school 

> > > classes

> > > > Maths

> > > > Bio

> > > > etc...

> > > etc... 
 
The same process is done for each of the following data requirements - questions and scores. However, these will require us to process the new object into another object which is better suited for the game. 

An example can be seen here: 
```C#
// Initialize RoundData for Elliot and Array of set 
        questionSet = new RoundData[moduleSize];

        for (int i = 0; i < moduleSize; i++)
        {
            questionSet[i] = new RoundData();
            questionSet[i].module = specs.docs[0].classTag[i];

            // Initialize array of easy and hard questions 
            questionSet[i].hardOrEasy = new DifficultyData[2];
            questionSet[i].hardOrEasy[0] = new DifficultyData();
            questionSet[i].hardOrEasy[1] = new DifficultyData();

            questionSet[i].hardOrEasy[0].isHard = true;
            questionSet[i].hardOrEasy[1].isHard = false;

            // Get number of "Easy" and "Hard" questions
            int[] diffCount = GetEasyNumber(questionList[i].docs);

            // Define number of questions per module 
            questionSet[i].hardOrEasy[0].questions = new QuestionsList[diffCount[0]];
            questionSet[i].hardOrEasy[1].questions = new QuestionsList[diffCount[1]];

            int easyCount = 0;
            int hardCount = 0;

            for (int j = 0; j < questionList[i].docs.Count; j++)
            {
                // Check number of options for question 
                int numberAnswers = GetNumberAnswers(questionList[i].docs[j]);

                // Fill easy questions with difficulty == hard
                if (questionList[i].docs[j].difficulty == "Hard") {

                    // Create question instance 
                    questionSet[i].hardOrEasy[0].questions[hardCount] = new QuestionsList();
                    // Fill question
                    questionSet[i].hardOrEasy[0].questions[hardCount].question = questionList[i].docs[j].question;
                    // Fill answers for the question 
                    questionSet[i].hardOrEasy[0].questions[hardCount].answers = new AnswersList[numberAnswers];
                    FillEasyAnswers(numberAnswers, questionSet[i].hardOrEasy[0].questions[hardCount].answers, i, j);

                    hardCount++;
                }

                // Fill hard questions with difficulty == easy 
                else if (questionList[i].docs[j].difficulty == "Easy") {

                    // Create question instance 
                    questionSet[i].hardOrEasy[1].questions[easyCount] = new QuestionsList();

                    // Fill question
                    questionSet[i].hardOrEasy[1].questions[easyCount].question = questionList[i].docs[j].question;
                    // Fill answers for the question 
                    questionSet[i].hardOrEasy[1].questions[easyCount].answers = new AnswersList[numberAnswers];
                    FillEasyAnswers(numberAnswers, questionSet[i].hardOrEasy[1].questions[easyCount].answers, i, j);

                    easyCount++;
                }
            }
        }
```

#### Database classes:
##### Question database

| Module |         Questions         |  Difficulty | Number Question | Answer 1 | Answer 2  | Answer 3 |
|:------:|:-------------------------:|:-----------:|:---------------:|----------|-----------|----------|
| French | How do you say a canvas ? | Easy / Hard |        3        | toile    | sac       | cave     | 

##### User account data 
| User |      Email    | Password | School | Classes | Highest score | Modules signed up |
|:----:|:-------------:|:--------:|:------:|:-------:|:-------------:|:-----------------:|
| jmb  | jmb@mail.com  |   fakeP  |  ICL   |   EEE   |      24       |  {ENG, MAT, SCI}  |

##### Teacher account data 
| User |     Email    | Password | School |   Classes  | Modules taught | 
|:----:|:------------:|:--------:|:------:|:----------:|:--------------:|
| tom  | tom@mail.com |  fakeT   |   ICL  | {EEE, BIO} |   {ENG, MAT}   |

[Back to top](#Contents)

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

<img src="https://github.com/ej3517/DeeperThanBlue/blob/master/Images/spawningObjectExplained.png" width="500">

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

The **Reef** is continuously spawned during the game. In order to optimise the code, GameObjects are created during the game using prefabs and destroy when they become useless to the game. As the result the number of GameObject on the scene is almost constant and it reduces the complexity.

#### Other moving GameObject

List of the GameObjects that use the ```Instance()```/```Destruction()``` option to be generated :
* The trash : ```Obstacles``` class
* The shell : ```SpeedRing``` class
* The Skull : ```QuestionBlob``` class

#### Object pooling explained with the Quiz Game

![QuizGame](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/QuizGameScene.png)


The answer buttons in the answer panel of the question window pop-up are updated using **Object Pooling**. It is done in *QuizGameController.cs* and *SimpleObjectPool.cs*.

```C#
 private void ShowQuestion()
    {
        //////////////////////////  FIRST PHASE  //////////////////////////// 
        while (answerButtonGameObjects.Count > 0)
        {
            answerButtonObjectPool.ReturnObject(answerButtonGameObjects[0]); // SimpleObjectPool.ReturnObject()
            answerButtonGameObjects.RemoveAt(0);
        }
        //////////////////////////  SECOND PHASE  ///////////////////////////  
        for (int i = 0; i < questionData.answers.Length; i++) // for all the possible answers to this question
        {
            GameObject answerButtonGameObject = answerButtonObjectPool.GetObject(); // SimpleObjectPool.GetObject()
            AnswerButton answerButton = answerButtonGameObject.GetComponent<AnswerButton>();
            answerButton.SetUp(questionData.answers[i]);
            answerButtonGameObject.transform.SetParent(answerButtonParent, false); // add the buttons to the Answer panel
        }
    } 
``` 

The ```ShowQuestion()``` method performs the **Object Pooling**.

**First phase** (look at the comments in the code above) : remove all the answer buttons from the panel by calling ```SimpleObjectPool.ReturnObject()```. This method pushes all the answer buttons from the previous question into a pool, a ```Stack``` of GameObjects, while deactivating them.

**Second phase** : activate some of the GameObjects from the pool with the updated content by calling ```SimpleObjectPool.GetObject() ```. If there are not enough answer buttons in the pool to display all the possible answers a new answer button GameObject is instantiated. Therefore we only call ```Instantiate()``` when it is necessary and we never use ```Destroy()```. Finally allocate all the new answer buttons into answer panel to be displayed during the game.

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

[Back to top](#Contents)

## Coding game

![CodingChallengeScene](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/CodingChallengeScene.png)
#### Description
The coding challenge aims to teach children the fundamental reasoning behind programming. This is done by using a simple drag and drop interface for them to create their programs. The blue [Blocks Area](#Blocks-Area) bellow shows which blocks they can use as well as making it clear what each block does. The user can drag blocks from here over to the red [Coding Area](#Coding-Area) on the right to build their programs. When the user presses play, the green arrow will guide them through their program and showing the output in the [Game Area](#Game-Area).
#### Design Decisions
The main decision to be made was how to structure the game. There were two main options. Option 1 was to create a large text box where the user could type their scripts, and option 2 was to drag and drop instruction blocks. 

The advantage of using the text box option was that it would use considerably less space than the drag and drop method. It would be a lot easier to implement new features which in turn would give the user more freedom to create programs. 
The disadvantage of using the text box approach however is that it is not very user friendly to type on a mobile application as well as being more difficult to learn. This in turn would mean that tutorials would have needed to be made so that the user would understand how to use our language. We came to the conclusion that this would make the game less entertaining. Making the player type would also in turn result in more mistakes, causing the user to have to debug their typing rather than their actual algorithm. 

The block approach solves most of the disadvantages of the scriptable text box. The drag and drop approach makes it very simple to use as well as the user can clearly see what needs to be done. This approach also makes it easy for the user to use trial and error, as they are able to visualise the program as it runs. 
The disadvantage of using blocks to code is that it is quite difficult to implement new blocks, in particular blocks with scopes. This means that the user is limited to the few operations given to them, and are not able to explore more advanced options once they have mastered the basics. 


The conclusion was to go for the block approach as the game is targetting KS2 students who most likely have very little coding experience. The aim of the coding challenge is to give them a gentle introduction to the coding principles. 

#### Blocks Area
The blocks area is the blue area along the bottom. Here the player can see which blocks are available from them to use. To use a block you drag it over to the coding area on the right. When you start dragging a new instance of the block is created.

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
![Polymorphism](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/UML_Diagram.png)

All the blocks have to have an overloaded version of the traverse function. This is because each block has it's own unique properties. The block class and the loop class contain a few more helper functions so that the scope can grow along with its content. To make this work each block will broadcast it's size to the block above. Loop blocks will check if the broadcast comes from the block bellow, or a block within the scope. To make sure nested loops work, the loop block will also broadcast it's size to the block above.

The getParent function is an example of a function that would never be overloaded as each block will always only be connected to a single block above.

#### Coding Area

The coding area is where the user will create the program. After dragging blocks over from the blocks area they can reorganise them as they wish. The area is also scrollable if more space is required.

Blocks can be dragged around and dropped on top of other blocks to link them together. Several blocks can be dragged at once by only moving the top block. This is also how you split connected blocks. 

The bin is used to remove blocks that are not needed. The user can either drag a single block or a section of blocks on to the bin to delete them. They can also click the bin to have the option to delete all blocks. 

Once the user has built their program they can hit the play button which will always be pointing next to the start block. The start block can neither be moved nor deleted. The first thing that is done is to check if the program is a valid structure. If it is not, the program will not run at all. Each block behaves differently as explained in the block area section above. As the program is traversed each block will send off a different event to be caught by the game area. 

The player can move several blocks at a time by dragging the top block. This was achieved by setting the block as a child of the block they are attached to. This is a feature of Unity where the objects local Coordinates are always in respect of the parent object.

#### Game Area
The game area is where the user can see the map they need to navigate through. The grid-map is currently being loaded from a file and scaled to fit the given area.
The map file can currently contain the following symbols to specify the state of a cell:
+ o - Indicates an empty cell
+ x - Indicates an occupied cell
+ s - Indicate the starting point
+ e - Indicates the end   

When the user hits the play button in the coding area, the button will fire off events as it traverses the program. These events will be caught by the game area which will update the grid. 

[Back to top](#Contents)

## Profile and leaderboard
### Introduction and design

The profile scene is the place where the user can access their personal best scores and have access to a list of the questions that were not answered correctly or remained unanswered in the past. This enables to view the questions, together with an explanation on the correct answer. 

The scene can be accessed with buttons both from the MainMenu and the GameOver scenes. Once in scene, the left part of the screen remains fixed as a menu, whilst the right side changes according to what the player decides to view. The implementation can be seen in the following pictures.

![Profile1](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/ProfileScene1.png)

![Profile2](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/ProfileScene2.png)

### Coding
This section deals with the decisions behind the coding of the personal leaderboard. It involves a description of the overall structure of he scene; a more detailed description of the coding behind the Highscores table and the Statistics pie graphs; a justification on the choice of using PlayerPrefs to store the data.

#### General Structure
The personal profile is implemented as a separate scene, that is loaded from the MainMenu or the GameOver scenes when the user chooses to access its profile. 

The right part is the menu, that is a window always active (i.e. visible in the scene). The buttons are used to control the other windows that appear and disappear on the right, making sure that only one window is active at the same time. This is done in```profileButtonHandler.cs```.

#### Highscores
The code ```myHighscoreTable.cs``` stores and displays the best scores. These are stored in an ordered list containing the 10 best scores and the date and time when these were performed. Code is also added to deal with the cases when the list is empty and needs to be initialised. This would happen before the user has started playing and whenever he decides to reset its information. 

#### Statistics
The codes ```PieGraph.cs```  and ```PieGraphQ.cs``` produce the pie graph for the win/lose statistics and for the questions respectively. The graphs are displayed by instantiating the wedges with the correct amplitude (based on the percentage that is to be represented) and rotation (based on the amplitude of the previous wedges). The data for the charts is retrieved from PlayerPrefs with the keys _timesWon_ and _timesLost_, _timesRight_ and _timesWrong_.

#### PlayerPrefs
The information is stored in PlayerPrefs (i.e. in the game) rather than in the database because personal information does not need to be shared with anyone else, apart from the case when one achieves a particularly good result, in which case this is likely to be included in the Leaderboard. Moreover, using playerPrefs is much less expensive in terms of computational effort when compared to sending data to the cloud.

The method **SetString** is used to set the value of the preference identified by the chosen key. The method **Save** writes all the modified preferences to disk.

The keys that are used are _timesWon_ and _timesLost_ for information on whether a player has scored more than 50, _timesRight_ and _timesWrong_ for the number of times one answered correctly or wrongly to the questions. 

The key _highscoreTable_ stores (as a json) an object **Highscores** that is a list of highscore entries (each containing information on the score + the date and time when this was performed). The reason why the list can not be used directly is that only a single object can be transformed into a json. The problem is easily solved by creating the object **Highscores** that only comprises of the highscores entry list. To illustrate this, a piece of code from ```myHighscoreTable.cs``` showing the structures discussed is shown below:

```c#
    private class Highscores{
        public List<HighscoreEntry> highscoreEntryList;
    }

    [System.Serializable]
    private class HighscoreEntry{
        public int score;
        public string date;
    }
```

### Reset
The reset button activates a window on top of the scene (a picture can be found at the end of the subsection), where one can choose to preserve the information and go back to the menu, or reset its data.

Confirming the reset allows to clear the information stored in PlayerPrefs regarding the best scores and statistics on the performance and number of questions correctly answered, without deleting the rest of the information stored in PlayerPrefs (username and password). The code that does this is ```profileButtonHandler.cs``` 

## Leaderboard 

The Leaderboard is an important feature in Flappy Fish which allows students to compare their performance with their classmates. Because each student can sign up to different modules. The Leaderboard UI was designed to let students choose which module leaderboard they want to sign up to. 

[Back to top](#Contents)

# Ethical and sustainability report

### Ethics

#### Data protection
* Since database is storing personal information like name and email addresses, data protection laws must be considered in accordance to [The Data Protection Act 2018](http://www.legislation.gov.uk/ukpga/2018/12/contents/enacted).
* There are stricter laws based on certain parameters like race and gender, which is not applicable to DeeperThanBlue because the game does not log these.

#### Impact of DPA 2018 on DeeperThanBlue
Everyone responsible for using personal data has to follow strict rules called 'data protection principles'. They must make sure the information is :
* used daily, lawfully and transparently
* used for specified, explicit purposes
* used in a way that is adequate, relevant and limited to only what is necessary
* accurate and, where necessary, kept up to date
* kept for no longer than is necessary
* handled in away that ensures appropriate security, including protection against unlawful or unauthorised processing access, loss, destruction or damage

Taking the above into account, the game has been designed such that profiles can be deleted easily and the emails stored aren't used for any other purpose other than creating a game profile.

### Sustainability

#### Sustainability Awareness
* The game itself is based around ocean wildlife and perpetuates the idea of the negative impact fishing can have on marine life.
* The scope of the game can be easily extended to teachers setting questions based on geography/science, so that questions can teach children about the impact and management of climate change.

#### Physical Sustainability Impacts
The game requires no manufacturing and hence there are no negative impacts from development.

[Back to top](#Contents)

# Record of meeting

## Week 1 - 27/04

### Meeting 1 With Jon Mc Namarra

#### Game

Building an autonomous is no longer an option because we must work remotely. IBM would like to turn the project into **Educative Video Game**. It would be addressed to 10-13 years old who must stay at home because of the lockdown.
The game should have the following features:

* The use of Watson to adapt the Game to the player 
  * Ask some questions, for example "How was your day?" to get personality insight of the user, adventurous, careful, ...
  * Interact with the user and analyse the speech, the tone, angry, happy. It should have an effect on the game, on the level, maybe the environment, ...
  * Use of the image recognition for some of the mission in the game

* Use the API of a weather forecast company to adapt the environment of the game according to the location of the player.

* Use of Node-RED could be possible:
  * Presenting the damage of the board on a dashboard
  * Presenting the feeling of the player on a dashboard

* Start with the game and maybe add some IoT like a LCD screen or a RaspberryPi, ... if there is enough time

* Advice to do a grader list of the game features to reduce the scope:
  * What we want
  * What we need
  * What could be amazing

* There is someone at IBM who has already worked with Watson to Unity, apparently we could get his contact details and ask some advices.

#### For Next time 

* Everyone should do a video about himself
  * Who we are 
  * Uni/Degree
  * Update about the project and your contribution this week
  * What you plan on doing for next week
* Present a solution idea

### Personal Work

The first week consisted in becoming familiar with the Unity Software and researched possible resources for the project. All team members looked for online tutorials classes about Unity and different resources shared them to the group. Here are few examples: 

- [How to simulate and train an image set with Unity](https://www.youtube.com/watch?v=E-uk9DtcOS8) 
- [Github Tutorial - Tom Clarke](https://github.com/tomcl/HowToUseGitTJWC)
- [Weather API](https://openweathermap.org/current)
- [Unity web GET](https://docs.unity3d.com/ScriptReference/WWW.html)
- [Github IBM examples with Watson and more](https://github.com/johnwalicki?tab=repositories)
- [Flappy Bird Unity tutorial](https://www.youtube.com/watch?v=b5Wpni9KPik)              

## Week 2 - 04/05

### Meeting 1 with Ayush Bhandari

#### Advices:
- We should use StackOverflow if we have have very specific questions.
- We should create a Word document on google drive so we can share our our on going work with both instructors. 
- Contact Mc Namarra for addition information on the project description.

### Personal Work

#### Issues with the Open Map idea

![Open Map Game](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/open%20map%20game.png)

After careful consideration and a further discussion with our supervisor, it became evident that to have a full functioning game as initially planned, at the least the one aimed at start, might be **over-ambitious** in the timeframe given. Besides, the game does **not seem interactive enough** and we lack enough ideas to use the IBM APIs in this type of game. 

The team decided to meet again, Tuesday 5th May, to bring completely different ideas which would still help the communities during the COVID-19 crisis. 

#### Different New ideas for the game

All the different ideas are discussed in [Idea development](#Idea-development).

### Final Group Meeting 

#### Choosing final idea
We evaluated the other ideas we came up with and explored the feasibility of it by testing features in Unity and IBM APIs to see how easy it would be to adapt to each idea. The criteria we used to evaluate included the following:
* Is it suitable for the target audience: engaging and easy to play?
* Can we deliver the project to a good standard in the given timeframe?
* Can we use IBM APIs to showcase their technologies?
* Does it fit the brief such that it encourages remote studying in a fun and effective way?

Based on this criteria, we chose to develop the arcade game (more thorough analysis shown in the Idea Development section).

#### Work for next meeting
* Consult the idea with Jon
* Continue learning and getting familiar with the technologies that will be potentially used.

## Week 3 - 11/05

### Meeting 2 With Jon McNamara
We described the game that we are changing to since the last meeting we had with Jon. He loved the idea! Suggestions given:
* Add a coding game to teach students programming at a basic level.
* Keep the game in single player.
* Disregard the idea of incorporating NodeRed since the game is complicated enough to develop in the timeframe.

Following this meeting, we went and further developed the idea (explained in detail in the Idea Development section). After this, we split up tasks to start developing the game.

### Work done during week
#### Database
Used node.js and MongoDB (as suggested by Jon) to create a CRUD app that would allow teachers to set questions. Basic framework used is found on [this website](https://zellwk.com/blog/crud-express-mongodb/). Tried using HTML to make the UI but there was no way of dynamically adding content which is what would be required for the teachers. Hence, used a template engine (embedded JavaScript) to generate the HTML.

No serious problems encountered during the development of the CRUD app but at one point the server couldn't process the post request because of an issue with the MongoDB collection (perhaps because of error in typing the collection name). This was overcome by replacing the faulty collection with a new one.

#### Unity
* Designed Flappy bird as a base for the project
* Added object spawning : trash, speedRing and QuestionBlob
* Created Multiplayer scripts in case McNamara accepted it to be multiplayer compatible.
* Started basic work on designing the coding game

### Work for next time:
* Include Watson Language Translator API such that when the teacher inputs a word to be translated, the translation is done automatically.
    * Database stores questions inputted from a webpage and translates using the Watson language translator API. MongoDB atlas is the database that is being used.
    * Upon the game asking for a translation, unity records the voice, which is converted to text (with watson services and nodered).
    * The transcription is assessed by comparing it to what has been stored in the database. It is then indicated whether the player is correct.
* Game : spawn obstacles and power-ups in the game scene and change the design to stand out from Flappy Fish.

## Week 4 - 18/05

### Work done during week
#### Database
From last week, Watson has been integrated with the database and the translations come up automatically on the host website. However, the quality of translations was not always acceptable for the use. For words with several correct translations, Watson would only identify one. For the purposes of teaching children languages, this would not be effective. **Hence, Watson is no longer used to aid the language translation features.** We discussed this with Jon and he agreed that our alternative solution (whereby the teacher would input the correct answers themselves) is more suitable. 

#### Unity
- Added the Game Over UI
- Added a score counter
- Designed the boat and tuned the relative speed of the fish with respect to the boat. The fish speed is fluctuation according to the objects touched.
- Added drag and drop blocks to the coding game.

#### Web App
- Started to build web app in Node.js 
- Looked at hosting solutions for the website
- Created the first form page without any added functionality 

## Week 5 - 25/05
### Work done during week
#### Database:
MongoDB is suitable but doesn't have a good HTTP REST API and because of that, it is easier to integrate a serverless database with IBM Cloudant. Moreover, Cloudant is built on open source Apache CouchDB: this means that it is easy to replicate data across different databases. It is logical to use IBM Bluemix to host this website.

#### Unity
* Designed the quiz game : the question appear with a timer when the fish hits a shell.
* Tuned the score update and the fish state with the player answer.
* Added the loop block and fixed so that the size changes with the scope length. 
* Added a Profile scene to view information on the personal performance.

#### Web App
* Implemented basic website on the IBM Cloud Foundry server
* Experimented with different databases and did research on which would suit the project better

#### Miscellaneous
Draft leaflet produced and sent to supervisors for further feedback. Version 1 of the leaflet was modified to reduce the amount of text and include more diagrams for clearer view of how technologies link to each other.

## Week 6 - 1/06
### Work done during week
#### Unity
* Tuned the all game :
   * Fish speed / Boat speed / Floating object speed
   * The way the points are gained : distance / easy question / hard question
* Design a continuous scrolling background (animation)
* Change the design of the game, choose the final sprites for the game
* Added the variable blocks and block spawning
* Designed the Highscores window in the profile scene


#### WebApp 
* WebApp MainPage:
  * Added login and register page with redirect to main form 
  * Implemented login with cookie emission
* Database:
  * Associated Cloudant to the server App
  * Implemented basic insert and query functions in server on Node.js 

### Miscellaneous
* Leaflet changed according to feedback from supervisors and submitted

### Work for next week
#### Miscellaneous
* Create an introductory video about the project for McNamara

## Week 7 - 8/06

### Work done during week
#### Unity
* Used the loading page to fetch the question from the database and then use the data to update the quiz game.
* Added menus and pop-up boxes to the coding game
* Designed the Statistics window in the profile scene, and perfectioned the reset option.

#### Web App 
* Website: 
  * Added side bar for account navigation
  * Added question view form to give user info in regard to submitted questions
* Database: 
  * Tested database with CURL command line to get better API intuition

## Week 8 - 15/06
### Work done during week
#### Unity
* Added animation to the game
* Added music and sound effect
* Leaderboard:
  * Added the Leaderboard UI 
  * Matched module and school queries to fill leaderboard entries for TOP 10 students on each module
* Added the Login scene
* Cloudant Interface:
  * Implemented the ```CloudantInterface.cs``` container and processed the JSON string data into a C# object to be used by the ```QuizGameController.cs```
* Fixed bugs and improved the overall player experience. 

#### WebApp 
* Added dynamic module registering to the database
* Fixed minor bugs throughout the App 

[Back to top](#Contents)

# Record of testing

### Watson/IBM Cloud
|Date| What is being tested | Any problems encountered|
|---|---|---|  
|04/05/2020|How well does Watson translator API work|Tested on NodeRED but found that the time taken for translation is too long for it to be feasible for playing during the game|
|05/05/2020|How well does Watson speech to text work|Tested in Unity but found that the accuracy was low on short sentences as well as the response time being slightly long for an arcade game|
|06/05/2020|How well does Watson text to speech work|Tested in Unity and found that the response is clear and easy to understand, however, Mathematical formulas come out distorted|

### Database/Website
|Date| What is being tested | Any problems encountered|
|---|---|---|  
|08/06/2020|MongoDB and node.js CRUD app's ability to process post, get, put and post requests with the EJS interface| Worked fine, small problem with MongoDB collections but fixed with replacing the old collection|
|12/06/20|Using Node.js and EJS in conjunction to make a dynamic interface| No problems encountered at current stage of development, potential future rework required in case of increase of users.|

### Game/Unity
|Date| What is being tested | Any problems encountered|
|---|---|---|   
|Daily|Play mode tests : you can run Play Mode tests as a standalone in a Player or inside the Editor. Play Mode tests allow you to exercise your game code, as the tests run as coroutines if marked with the UnityTest attribute.| The Play Mode is used with a console that returns the possible warning and errors in the game with some detailed explanation.|
|07/05/20| Testing to see if the multiplayer scripts are workable | No majour issues, but collisons would need to be resolved some how|
|08/05/20| The Flappy Fish is finished : Game scene working with background, moving bird, death when collides with the ground and the pipes| GameObjects continues after death of character. Fixed with creating an event in the script which turns the Fish Rigidbody2D to static, freezes the other Objects and displays the 'Game Over' window pop up |
|16/05/20| The Escape game is finished : Game scene working with background, moving fish and boat. The obstacles and the power-ups (```speedRings``` and ```questionBlobs```) are correctly spawned. The game is over when the fish collides with either the boat or the ```questionBlobs```| The floating objects are overlapping. Fixed by creating a timer in the ```Level``` script that triggers only one of the spawning methods every few seconds|
| 28/05/20 | Quiz Game : the questions with the dynamic answer panel are tested using a local database that can be manually filled in the editor | The content of the Answer buttons is correct but none of them are displayed in play mode. Fixed by setting ```worldPositionStays``` argument to false. This retains local orientation and scale.|
| 09/05/20 | Profile Scene with reset option | After reset, the Highscores window in the Profile fails to load. This was solved by initiating an empty list and storing it in PlayerPrefs when the information is deleted |
| 19/05/20 | Running the realeased version in debug mode. This was to ensure that all the errors created in the released build were errors we expected | No new bugs found |
| 20/06/20 | Game Build-in : the final app can be downloaded on GitHub for Mac and windows | No problems, the game is finished !!!|

[Back to top](#Contents)

# Conclusion

Concluding, we believe that the project has great potential and room for further development:
* Web App:
  * Detailed statistics page for displaying the student's performance.
  * Improved classification and personalisation of questions for students
  * API's for automatically fetching questions from sources to reduce time required to input them.
  * Integrating similar functionality into the game app.
* Game:
  * Improving design and aesthetics of the game and menu.
  * Implementation of the Watson text to speech feature to the arcade game.
  * Addition of Watson assistant to the coding game.
  * Character and scenery customisation and milestones to student profile.

In terms of the economical model of the project there are several options available:
* Free-to-Play and partnership with advertisement companies.
* Free-to-Play and added microtransactions for cosmetic content.
* Free-to-Play but add a cost to the creation of a teacher account.
* Spliting game features such as the arcade and coding game into Free-to-Play and Pay-to-Play content.

The model of choice will depend on the stage of development of the game. In the initial stages a more simple model such as the advertisement model will be used. However, during later stages any of the other three could be chosen depending on which one is more appropriate given the state of the game.

[Back to top](#Contents)

# Sources 

 - IBM, 2020. Sea Trials Begin For Mayflower Autonomous Ship's 'AI Captain'. [online] IBM News Room. Available at: [https://newsroom.ibm.com/2020-03-05-Sea-Trials-Begin-for-Mayflower-Autonomous-Ships-AI-Captain>](https://newsroom.ibm.com/2020-03-05-Sea-Trials-Begin-for-Mayflower-Autonomous-Ships-AI-Captain)
- Jabrils, 2019. Making AI App To Save Lives. [online] YouTube. Available at: [https://www.youtube.com/watch?v=E-uk9DtcOS8](https://www.youtube.com/watch?v=E-uk9DtcOS8)
- Clarke, T., 2019. How To Use Git: Operations And Core Concepts. [online] GitHub. Available at: [https://github.com/tomcl/HowToUseGitTJWC](https://github.com/tomcl/HowToUseGitTJWC)
- Unity Technologies, 2020. Unity Documentation. [online] Docs.unity3d.com. Available at: [https://docs.unity3d.com/Manual/index.html](https://docs.unity3d.com/Manual/index.html)
- Walicki, J., 2020. Node-RED Tutorials. [online] GitHub. Available at: [https://github.com/johnwalicki?tab=repositories](https://github.com/johnwalicki?tab=repositories)
- Code Monkey, 2019. Making Flappy Bird In Unity 2019 (Complete Unity Tutorial For Beginners). [online] YouTube. Available at: [https://www.youtube.com/watch?v=b5Wpni9KPik](https://www.youtube.com/watch?v=b5Wpni9KPik)
- Charger Games, 2018. Unity 2D Infinite Scrolling Background ( For Endless Runner Games ). [online] YouTube. Available at: [https://www.youtube.com/watch?v=epRPKFsOPck](https://www.youtube.com/watch?v=epRPKFsOPck)
- Unity Technologies, 2019. Recorded Video Session: Quiz Game 1 - Unity Learn. [online] Unity Learn. Available at: [https://learn.unity.com/tutorial/live-session-quiz-game-1](https://learn.unity.com/tutorial/live-session-quiz-game-1)
- graphy: IBM, 2020. IBM Cloud Docs. [online] Cloud.ibm.com. Available at: [https://cloud.ibm.com/docs/cloud-foundry/getting-started.html](https://cloud.ibm.com/docs/cloud-foundry/getting-started.html)
- Ortega, K., 2020. IBM-Cloud/Get-Started-Node. [online] GitHub. Available at: [https://github.com/IBM-Cloud/get-started-node](https://github.com/IBM-Cloud/get-started-node)
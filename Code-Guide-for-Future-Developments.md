# Code Guide

In this page, future developers can find a basic guide through our code. The goal is to help you find what you might be looking for and ways we might think it could be improved our implementation. 

To do this we will show which folders contain what part of the code and how they might be dependent on other scripts. 

## Main Repo Tree

 * Repo
   * Main Game

   * Multiplayer scripts

   * IBM Watson Api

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

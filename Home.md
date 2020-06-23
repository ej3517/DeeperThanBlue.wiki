Welcome to the DeeperThanBlue wiki!

This page host the pitch, and directs you to all the project documentation.

# Contents

1. [Introduction](#Introduction)
2. [Idea development](#Idea-development)
   1. [Idea 1](#Idea-1)
   2. [Idea 2](#Idea-2)
   3. [Idea 3](#Idea-3)
3. [Final Solution](#Final-Solution)
   1. [Database](#Database)
   2. [Website and Backend decision making ](#Website-and-Backend-decision-making )
   3. [Arcade game](#Arcade-game)
   4. [Programming game](#Programming-game)
   5. [Profile and leaderboard](#Profile-and-leaderboard)
4. [Ethical and sustainability report](#Ethical-and-sustainability-report)
5. [Record of meeting](#Record-of-meeting)
6. [Sources](#Sources)


# Introduction
# Idea development

## Idea 1 

Open world
<br />

![Image_1](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/idea1.png)

## Idea 2 

Arcade Game
<br />

![Arcade Game Story Line](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/Arcade-Game-Story-Line.gif)

## Idea 3 

Open world learning resource:

A large open world map where students interact with Watson who will guide them to questions for them to complete. The questions will be placed around the map. The teacher can write down the questions or tasks and specify what kind of format they prefer, e.g. Multiple choice or text answers. Potentially also add questions that could be answered in groups. 
If multiple players, Watson may you go and help someone else answer a question you have answered before or you have been able to answer similar questions. Also, a possibility for Watson to help by analysing the tone of the reply to make sure it comes across as clear and friendly.

The aim is to use Watson as a kind of friendly helper to encourage and guide the students through their homework set by the teacher. If multiplayer is possible it will also there to help the students in how they communicate when trying to assist each other. 
 
IBM APIs:
* Watson assistant
* Natural Language Understanding
* API connect
* Personality Insite?
* Natural Language Classifier?
* Other APIs:
* Weather API
* Natural Language generation API (IBM third party)
* Microsoft Teams API?

# Final Solution

## Database

### Initial implementation: Language questions - 20/05/2020

<img src="https://github.com/ej3517/DeeperThanBlue/blob/nl1117/wiki.jpeg" width="250">

Image above shows the use cases and their respective solutions.

1. Database stores questions inputted from a webpage and translates using the Watson language translator API. MongoDB atlas is the database that is being used.
2. Upon the game asking for a translation, unity records the voice, which is converted to text (with watson services and nodered).
3. the transcription is assessed by comparing it to what has been stored in the database. It is then indicated whether the player is correct.
   
**Problems identified when developing this implementation:**
* Watson tested and found to be inaccurate.
* Watson gives only one translation for a word/phrase which may have different translations.For example, if an English phrase has 2 English translations, on one of these translation would be seen as correct.
* The teacher does not have control over which translation to present to the students.
* Would need for a different way to add other subjects (for example, the previous method would not work for inputting maths questions since Watson would not be used)
* MongoDB lite wasn't appropriate for our use: problems encountered with hosting on a public domain

### Changed implementation - 04/06/2020
 [insert new diagram]
* Not using Watson
* Using IBM Cloud Foundry technologies: Database is now stored using IBM Cloudant and the user interface is now deployed on IBM Bluemix.

**Added feature**: enables several profiles which can play and track points for the leaderboard.

### Database classes:
#### Question database

| Module |         Questions         |  Difficulty | Number Question | Answer 1 | Answer 2  | Answer 3 |
|:------:|:-------------------------:|:-----------:|:---------------:|----------|-----------|----------|
| French | How do you say a canvas ? | Easy / Hard |        3        | toile    | sac       | cave     | 

#### User account data 
| User |      Email    | Password | School | Classes | Highest score | Modules signed up |
|:----:|:-------------:|:--------:|:------:|:-------:|:-------------:|:-----------------:|
| jmb  | jmb@mail.com  |   fakeP  |  ICL   |   EEE   |      24       |  {ENG, MAT, SCI}  |

#### Teacher account data 
| User |     Email    | Password | School |   Classes  | Modules taught | 
|:----:|:------------:|:--------:|:------:|:----------:|:--------------:|
| tom  | tom@mail.com |  fakeT   |   ICL  | {EEE, BIO} |   {ENG, MAT}   |

## Website and Backend decision making 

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

## Arcade game

## Programming game
TODO - The coding game can be found [here](/ej3517/DeeperThanBlue/wiki/Unity#Coding-Challenge)
## Profile and leaderboard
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

# Record of meeting
# Sources 

# Idea development


### Idea 2 
[Watson based learning resource](https://drive.google.com/file/d/1Zfsk-VFXW4yOoj7JCJomXhrvF1wdJ-MT/view?usp=sharing)
### Idea 3 
[Arcade Game](https://drive.google.com/file/d/1_mgXOplV8QXQcWRsxtvVPhkRE0c3e8VC/view?usp=sharing)



|**Idea #**|**Advantages**|**Disadvantages**|
|:------:|:------:|:------:|
|**1**| Engaging and varied to play| Ambitious to pursue given the timeframe, theme too specific for KS2 curriculum|
|**2**|Useful for teachers to monitor, multiplayer (like Minecraft) so more fun for students|Not straight-forward to play|
|**3**|Easy to play, teachers can monitor|Maybe too simple to play so might get repetitive|

### Game Story Line

Access to all the ideas files about the story line of the game:[Story Line](https://drive.google.com/drive/folders/1s_wPBAHZPzPMP5Z5o4wDBfBWer0rwzc_)

# Past and Ongoing Development

## Unity

All the decisions made, explanation of the C# code, the the potential game games assets, ... :[Unity](https://github.com/ej3517/DeeperThanBlue/wiki/Unity)

## Database / Website / Watson API

This work revolves around the format on which the questions for KS2 students would come up. The idea development can be found here :[Ideas development](https://github.com/ej3517/DeeperThanBlue/wiki/Database---Watson-API)

Decision making and technicalities can be found in : [Website](https://github.com/ej3517/DeeperThanBlue/wiki/Website)

## Player Profiles

Development of implementing different student profiles in the game: [Player profiles](https://github.com/ej3517/DeeperThanBlue/wiki/Player-profiles)

## Possible Resources

Here is the documentation for all the possible resources that could be used for the project : [Possible Resources](https://github.com/ej3517/DeeperThanBlue/wiki/Possible-Resources)

## Work Archive 

Here is the archive of what have been done during each week : [Work Archive](https://github.com/ej3517/DeeperThanBlue/wiki/Work-Archive)


# Sustainability and ethical considerations
Here are the considerations of the game : [Sustainability and ethics](https://github.com/ej3517/DeeperThanBlue/wiki/Sustainability-and-Ethics)


# Interesting Links 

- [IBM older project](https://newsroom.ibm.com/2020-03-05-Sea-Trials-Begin-for-Mayflower-Autonomous-Ships-AI-Captain)
- [UNITY EXAMPLE - HOW TO SIMULATE AND TRAIN AN IMAGE SET WITH UNITY](https://www.youtube.com/watch?v=E-uk9DtcOS8) 
- [Github Tutorial - Tom Clarke](https://github.com/tomcl/HowToUseGitTJWC)
- [Weather API](https://openweathermap.org/current)
- [Unity web GET](https://docs.unity3d.com/ScriptReference/WWW.html)
- [Github IBM examples with Watson and more](https://github.com/johnwalicki?tab=repositories)
- [Flappy Bird Unity tutorial](https://www.youtube.com/watch?v=b5Wpni9KPik)
- [Scrolling Background}(https://www.youtube.com/watch?v=epRPKFsOPck)
- [Quiz Game Tutorial](https://learn.unity.com/tutorial/live-session-quiz-game-1)




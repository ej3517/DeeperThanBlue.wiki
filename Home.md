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
   2. [Website](#Website)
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

## Website

## Arcade game

## Programming game
TODO - The coding game can be found [here](/ej3517/DeeperThanBlue/wiki/Unity#Coding-Challenge)
## Profile and leaderboard
# Ethical and sustainability report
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




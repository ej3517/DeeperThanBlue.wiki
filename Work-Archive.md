# Week 1 - 27/04

## Meeting 1 With Jon Mc Namarra

### Game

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

### For Next time 

* Everyone should do a video about himself
  * Who we are 
  * Uni/Degree
  * Update about the project and your contribution this week
  * What you plan on doing for next week
* Present a solution idea

## Personal Work

The first week consisted in becoming familiar with the Unity Software and researched possible resources for the project. All team members looked for online tutorials classes about Unity and different resources shared them to the group. Here are few examples: 

- [How to simulate and train an image set with Unity](https://www.youtube.com/watch?v=E-uk9DtcOS8) 
- [Github Tutorial - Tom Clarke](https://github.com/tomcl/HowToUseGitTJWC)
- [Weather API](https://openweathermap.org/current)
- [Unity web GET](https://docs.unity3d.com/ScriptReference/WWW.html)
- [Github IBM examples with Watson and more](https://github.com/johnwalicki?tab=repositories)
- [Flappy Bird Unity tutorial](https://www.youtube.com/watch?v=b5Wpni9KPik)              

# Week 2 - 04/05

## Meeting 1 with Ayush Bhandari

### Advices:
- We should use StackOverflow if we have have very specific questions.
- We should create a Word document on google drive so we can share our our on going work with both instructors. 
- Contact Mc Namarra for addition information on the project description.

## Personnal Work

### Issues with the Open Map idea

![Open Map Game](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/open%20map%20game.png)

After careful consideration and a further discussion with our supervisor, it became evident that to have a full functioning game as initially planned, at the least the one aimed at start, might be **over-ambitious** in the timeframe given. Besides, the game does **not seem interactive enough** and we lack enough ideas to use the IBM APIs in this type of game. 

The team decided to meet again, Tuesday 5th May, to bring completely different ideas which would still help the communities during the COVID-19 crisis. 

### Different New ideas for the game

#### Arcade Game
<br />

![Arcade Game Story Line](https://github.com/ej3517/DeeperThanBlue/blob/master/Images/Arcade-Game-Story-Line.gif)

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
* Other APIs:
* Weather API
* Natural Language generation API (IBM third party)
* Microsoft Teams API?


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


# Week 3 - 11/05

## Meeting 2 With Jon McNamara
We described the game that we are changing to since the last meeting we had with Jon. He loved the idea! Suggestions given:
* Add a coding game to teach students programming at a basic level
* Disregard the idea of incorporating NodeRed since the game is complicated enough to develop in the timeframe.

Following this meeting, we went and further developed the idea (explained in detail in the Idea Development section). After this, we split up tasks to start developing the game.

#### Elliot and Toby: Unity
-
-
-

#### Nikki and Leo: Database
Used node.js and MongoDB (as suggested by Jon) to create a CRUD app that would allow teachers to set questions. Basic framework used is found on [this website](https://zellwk.com/blog/crud-express-mongodb/). Tried using HTML to make the UI but there was no way of dynamically adding content which is what would be required for the teachers. Hence, used a template engine (embedded JavaScript) to generate the HTML.

No key problems encountered when developing the app, although at one point the server wasn't processing the post request consistently and as expected. This was due to some error within MongoDB where the collection being called from the post function was not found. This was redone by deleting the collection and making a new one.

#### Joao: Leaderboard
-
-
-

### Work for next week
*
* Integrate Watson language translator API with the database server such that when the teacher inputs a language question, the word is translated automatically using the API. **Note:** it was considered that we don't use Watson for the database, and instead use it in the game itself using the Watson Unity SDK, but since Watson is quite slow to translate it would make the game slow-paced and impact how engaging it is for players.
*
# Week 4 - 18/05

#### Nikki and Leo: Database
From last week, the CRUD app used for teachers to post questions was already done and we were required to use the Watson API. The API key was added and the app worked such that Watson automatically translated. However, we noticed there were problems with the quality of the translation and some of the translations were not accurate or didn't offer alternative current translations. **Since these issues would negatively impact the educative aspect of learning the languages, we decided to exclude the use of Watson API.** In Week 3, Jon had mentioned this problem, so after discussing the alternatives he agreed that it would be better to find a different way of processing language questions.

# Week 5 - 25/05

### Changes in database:
1. Database technology: IBM Cloudant instead of MongoDB. 
2. Hosted using IBM Bluemix

Reasons for this changes were that it was easier to use

### Miscellaneous
Draft leaflet produced and sent to supervisors for further feedback. Version 1 of the leaflet was modified to reduce the amount of text and include more diagrams for clearer view of how technologies link to each other.

# Week 6 - 1/06

### Miscellaneous
* Leaflet changed according to feedback from supervisors and submitted
* For next week, create an introductory video about the project for McNamara
# Week 7 - 8/06
# Week 8 - 15/06
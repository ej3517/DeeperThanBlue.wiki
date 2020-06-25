|Date| What is being tested | Any problems encountered|
|---|---|---| 
|Watson/IBM Cloud| 
|04/05/2020|How well does Watson translator API work|Tested on NodeRED but found that the time taken for translation is too long for it to be feasible for playing during the game|
|05/05/2020|How well does Watson speech to text work|Tested in Unity but found that the accuracy was low on short sentences as well as the response time being slightly long for an arcade game|
|06/05/2020|How well does Watson text to speech work|Tested in Unity and found that the response is clear and easy to understand, however, Mathematical formulas come out distorted|
|Database| 
|---|MongoDB and node.js CRUD app's ability to process post, get, put and post requests with the EJS interface| Worked fine, small problem with MongoDB collections but fixed with replacing the old collection|
|Website|
|---|---|---|
|Game/Unity| 
|daily|Play mode tests : you can run Play Mode tests as a standalone in a Player or inside the Editor. Play Mode tests allow you to exercise your game code, as the tests run as coroutines if marked with the UnityTest attribute.| The Play Mode is used with a console that returns the possible warning and errors in the game with some detailed explanation.|
|07/05/20| Testing to see if the multiplayer scripts are workable | No majour issues, but collisons would need to be resolved some how|
|08/05/20| The Flappy Fish is finished : Game scene working with background, moving bird, death when collides with the ground and the pipes| GameObjects continues after death of character. Fixed with creating an event in the script which turns the Fish Rigidbody2D to static, freezes the other Objects and displays the 'Game Over' window pop up |
|16/05/20| The Escape game is finished : Game scene working with background, moving fish and boat. The obstacles and the power-ups (```speedRings``` and ```questionBlobs```) are correctly spawned. The game is over when the fish collides with either the boat or the ```questionBlobs```| The floating objects are overlapping. Fixed by creating a timer in the ```Level``` script that triggers only one of the spawning methods every few seconds|
| 28/05/20 | Quiz Game : the questions with the dynamic answer panel are tested using a local database that can be manually filled in the editor | The content of the Answer buttons is correct but none of them are displayed in play mode. Fixed by setting ```worldPositionStays``` argument to false. This retains local orientation and scale.|
| 09/05/20 | Profile Scene with reset option | After reset, the Highscores window in the Profile fails to load. This was solved by initiating an empty list and storing it in PlayerPrefs when the information is deleted |
|20/06/20| Game Build-in : the final app can be downloaded on GitHub for Mac and windows | No problems, the game is finished !!!|
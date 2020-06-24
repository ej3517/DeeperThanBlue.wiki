|Date| What is being tested | Any problems encountered| 
|---|---|---|
|---|How well does Watson translator API work|Tested on NodeRED but found that the time taken for translation is too long for it to be feasible for playing during the game|
|---|MongoDB and node.js CRUD app's ability to process post, get, put and post requests with the EJS interface| Worked fine, small problem with MongoDB collections but fixed with replacing the old collection|
|daily|Play mode tests : you can run Play Mode tests as a standalone in a Player or inside the Editor. Play Mode tests allow you to exercise your game code, as the tests run as coroutines if marked with the UnityTest attribute.| The Play Mode is used which display the possible warning and errors in the game with some detailed explanation.|
|08/05/20| The Flappy Fish is finished : Game scene working with background, moving bird, death when collides with the ground and the pipes| Game continues after death of character. Fixed with creating an event in the script which turn the Fish Rigidbody2D to static, froze the obstacles and display the 'Game Over' window pop up |
|16/05/20| The Escape game is finished : Game scene working with background, moving fish and boat. The ```Obstacles``` and the power-ups (```speedRings``` and ```questionBlobs```) are correctly spawned. The fish dies when it collides with either the boat or the ```questionBlobs```| The floating objects are overlapping. Fixed by creating a timer in the ```Level``` scriptwhich triggers one of the object spawning methods every few seconds. Therefore 2 objects cannot be spawned at the same time.|
| 28/05/20 | Quiz Game : the questions with the dynamic answer panel are tested using a local database that can be filled in the persistent scene | The content of the Answer buttons is correct but none of them are allocated in the Answer panel. Fixed by setting ```worldPositionStays``` argument to false. This will retain local orientation and scale.|
| 28/05/20 | Quiz Game : the questions with the dynamic answer panel are tested using a local database that can be filled in the persistent scene | The content of the Answer buttons is correct but none of them are allocated in the Answer panel. Fixed by setting ```worldPositionStays``` argument to false. This will retain local orientation and scale.|
|20/06/20| Game Build-in : the final app can be downloaded on GitHub for Mac and windows | No problems, the game is finished !!!|

|---|---|---|

|---|---|---|

|---|---|---|
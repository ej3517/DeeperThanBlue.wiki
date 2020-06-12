Explanation

# Initial implementation: Language questions - 20/05/2020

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

# Changed implementation - 04/06/2020
 [insert new diagram]
* Not using Watson
* Using IBM Cloud Foundry technologies: Database is now stored using IBM Cloudant and the user interface is now deployed on IBM Bluemix.

**Added feature**: enables several profiles which can play and track points for the leaderboard.



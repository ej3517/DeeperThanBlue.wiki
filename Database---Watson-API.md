Explanation

# Language questions

<img src="https://github.com/ej3517/DeeperThanBlue/blob/nl1117/wiki.jpeg" width="250">

Image above shows the use cases and their respective solutions.

1. Database stores questions inputted from a webpage and translates using the Watson language translator API. MongoDB atlas is the database that is being used.
2. Upon the game asking for a translation, unity records the voice, which is converted to text (with watson services and nodered).
3. the transcription is assessed by comparing it to what has been stored in the database. It is then indicated whether the player is correct.
   

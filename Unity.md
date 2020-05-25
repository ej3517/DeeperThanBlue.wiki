# Different Scene 
- Main Menu
- Loading
- Game Scene
- Leaderboard 

# Bird move

# How is the ground generated

# How the back ground created 

# Spawning of the floating objects

Once the bounds are set up the floating objects are spawned with respect to probability distribution:
The floating objects are spawned at random frequency ( f follow a uniform distribution between f1 = 1/0.8 =1.25 and f2 = 1/1.2= 0.8333) -> unpredictability
The type of object spawned is chosen based on probability -> unpredictability
- Trash —> 70% 
- Speed Ring —> 25%
- Deadly Question —> 5%
To perform the selection we generate a uniformly generated float “randomSelector” between 0..1.
- 0 <= randomSelector < 0.70 —> Trash
- 0.70 <= randomSelector < 0.95 —> Speed Ring
- 0.95 <= randomSelector < 1 —> Deadly Question 

# Question generation

# Boat Speed 

# Game Score

# Game Over UI
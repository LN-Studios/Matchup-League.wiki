## Overview
Player is an [Entity](https://github.com/lognog2/Matchup-League/wiki/Entities) class that represents a player, which is where the decisions for what fighters to draft and which order to play them in a game. Players can either be a CPU (controlled by the program) or a user (controlled by the person playing the game).

## Variables
- `String name` Player name, CPU players should end with "(CPU)" (Primary Key)
- `int strategy` Fighter selection [strategy](https://github.com/lognog2/Matchup-League/wiki/Player#strategy); also denotes whether player is a CPU or a user
### Foreign Keys
- `Team team` One-to-one; [Team](https://github.com/lognog2/Matchup-League/Team) that this player is associated with

## Strategy
Each player has a strategy which determines the order in which they play their fighters in a game.

### Strategy values 
(using default 5 FPG):
- -1: Bye player
- 0: Complete random {?, ?, ?, ?, ?}
- 1: Best-worst {1, 2, 3, 4, 5}
- 2: Worst-best {5, 4, 3, 2, 1}
- 3: Second-best {2, 3, 4, 5, 1}
- 99: User

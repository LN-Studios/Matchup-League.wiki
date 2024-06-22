## Overview
Game is an [Entity](https://github.com/lognog2/Matchup-League/wiki/Entities) class that represents a single game.

## Variables
- `int GID` Primary key; Auto-generated integer that uniquely identifies a game.
- `int round` The round this game takes place in.
- `String result` The name of the winning team, "Unfinished" is game has not yet been played.
- `int score1` The score of team1
- `int score2` The score of team2
### Foreign Keys
- `List<Team> teams` Many-to-many; A list (size 2) of the two [teams](https://github.com/lognog2/Matchup-League/wiki/Team) that are playing each other this game.

## Constructors
### Standard
The standard way of constructing a game is being given the round and the two teams playing in the game. A game is initialized with result being "Unfinished" and the scores being zero. After the game finishes, the result and scores are updated and merged into the database.
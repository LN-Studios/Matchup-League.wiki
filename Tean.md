## Overview
A team is an [Entity](https://github.com/lognog2/Matchup-League/wiki/Entities) class that represents a team.

## Variables
- `int TID` Primary key; a generated integer that uniquely identifies this team.
- `String name` The name of this team.
- `String location` If this is the first team read in with this location, the program constructs a new league with this location as the name. If such a league already exists, this team is added to it.
- `int wins` Number of wins this team has.
- `int gamesPlayed` Number of games this team has played.
### Foreign Keys
- `League league` Many-to-one; The [league](https://github.com/lognog2/Matchup-League/wiki/League) this team is part of.
- `List<Fighter> fighterList` One-to-many; The [fighters](https://github.com/lognog2/Matchup-League/wiki/Fighter) that are on this team.
- `Player player` One-to-one; The [player](https://github.com/lognog2/Matchup-League/wiki/Player) that controls this team.
- `List<Game> schedule` Many-to-many, the list of [games](https://github.com/lognog2/Matchup-League/wiki/Game) this team has played or will play. Since this is a many-to-many relation, a separate table is created, called schedule (Not to be confused with the gen class Schedule).
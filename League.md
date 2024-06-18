## Overview
A league is an [Entity](https://github.com/lognog2/Matchup-League/wiki/Entities) class that represents a league.

## Variables
- `int LID` Primary key; an auto-generated integer that uniquely identifies a league.
- `String name` Name of the league.
- `char tier` The tier this league is in; A is the highest. Tiers won't be relevant until 1.2
### Foreign Keys
- `List<Team> teamList` one-to-many; stores the [teams](https://github.com/lognog2/Matchup-League/wiki/Teams) that are in this league.

## Constructors
### From csv file
Each line represents one league and its values (except team list). Values separated by commas and stored accordingly. Currently, leagues are not read from a file and instead created by team's locations.
### From name
A league can be constructed just by name. It will have a default list size and be in tier C.
### Autogen
An auto-generated league will have a random name and be in tier Z.
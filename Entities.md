## Overview
The Entities class is an abstract class which all entity classes extend. In Hibernate, an entity is an object that can be stored in the database. Each entity has its own table, and entity objects can be persisted or merged into the database.

### Variables
- `static Repository entityRepo` a static Repository that allows entities to access the database when needed.
- `static Manager entityManager` a static Manager that allows entities to access methods within the Manager class.

### Methods
- `String randomName` Technically a method, but generates a random name by generating a UUID and taking the first eight characters.

## List of entities
- [Fighter](https://github.com/lognog2/Matchup-League/wiki/Fighter)
- [Team](https://github.com/lognog2/Matchup-League/wiki/Team)
- [League](https://github.com/lognog2/Matchup-League/wiki/League)
- [Game](https://github.com/lognog2/Matchup-League/wiki/Game)
- [Player](https://github.com/lognog2/Matchup-League/wiki/Player)
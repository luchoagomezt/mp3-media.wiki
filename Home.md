# Welcome to the mp3-media wiki!
I am starting this project to exercise my skills on clean architecture, clean code, and Acceptance Test Driven Development **(ATDD)**. This system is in the business of adding and editing MP3 files' tags. 

## Road Map
### Business Rules
The first element of the system is its core: the business rules and data. Robert Martin in his book "Clean Architecture" defines business rules as the rules and procedures that make or save money to the business.

### Entities
The two critical business rules or entities are **MP3 Files** and **ID3 V2 metadata tags**; these two entities will not change, both are the central core of the system architecture and do not depend on any other architectural element.

### User Cases
The next architectural element are the user case **inter-actors**. There would be one inter-actor per each user case.

### User Case One
The user invokes the executable jar file, for instance as follows:  
_java -jar id3tool /path/file.mp3_

The command returns a json string that could be empty If the mp3 file does not contain ID3 metadata tags:  
_{"title":"the title", "artist":"the artitst"}_



   
 

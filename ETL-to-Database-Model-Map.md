The ETL tools contain two variables -- `CSV_DATA` and `CSV_ETL_CLASSES` -- that map data files to ETL classes for 
specific entities of the database.  These tables build on each other and some data is required to be present before 
data in other tables can be loaded.  

Below is a chart of the database models, their dependencies, and the ETL classes that they map to.

Entity | Data Model | Dependencies | ETL Class 
-------|------------|--------------|------------
Competitions | DomesticCompetitions | Countries | CompetitionIngest
Competitions | InternationalCompetitions | Confederations | CompetitionIngest
CompetitionSeasons | CompetitionSeasons | Competitions, Seasons | CompetitionSeasonIngest
Clubs | Clubs | Countries | ClubIngest
Players | Players | Countries | PlayerIngest
Acquisitions | AcquisitionPaths | Players, Years | AcquisitionIngest
Salaries | PlayerSalaries | Clubs, Competitions, Seasons | PlayerSalaryIngest
Partials | PartialTenures | Players, Clubs, Competitions, Seasons | PartialTenureIngest
FieldStats | FieldPlayerStats | Players, Clubs, Competitions, Seasons | FieldStatIngest
GkStats | GoalkeeperStats | Players, Clubs, Competitions, Seasons | GoalkeeperStatIngest
LeaguePoints | LeaguePoints | Clubs, Competitions, Seasons | LeaguePointIngest

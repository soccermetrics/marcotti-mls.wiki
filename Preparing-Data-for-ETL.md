It is possible to load values into a database one record at a time, but it is much less painful to load values in 
bulk.  In order to populate the Marcotti-MLS databases properly, the data files must follow a specific format.  This 
page will describe the expected fields of the CSV-formatted data files and the fields that they map to in the data 
models.

Here are some general guidelines for producing high-quality data files for ingestion:

* Decide on a consistent naming style for clubs, competitions, and players -- informal, formal, or something in between.
* That said, formal names help reduce the chance of name collisions in the database.
* Country designations for clubs, competitions, and players **must** match the Country names in the database.
* Where required, use [Enumerated Type][enums] names in the data files.

## Country Names in Data Files

The **Countries** data model contains the FIFA names of the nations associated with the national football associations 
around the world.  These names sometimes differ from commonly written names for these countries.  There must be an 
exact match, so here is a list of these countries and the FIFA names that you need to use instead.

Instead of this Country name... | ...use this name instead
--------------------------------|--------------------------
Burma | Myanmar
China (mainland) | China PR
Congo Republic (Brazzaville) | Congo
DR Congo (Kinshasa) | Congo DR
East Timor | Timor-Leste
Ireland | Republic of Ireland
Ivory Coast | Côte d'Ivoire
North Korea | Korea DPR
South Korea | Korea Republic
Taiwan / Republic of China | Chinese Taipei
United States | USA

## Clubs

The Clubs CSV file contains name and country information about the team, as well as space to designate an 
abbreviation for the team.

Data from this file are mapped to the **Clubs** data model.

Field Name | Field Description | Mapped to Database
-----------|-------------------|--------------------
Name | Name of the club | `name`
_Symbol_ | Club abbreviation (max 5 characters) | `symbol`
Country | FIFA country of club | mapped by Countries to `country_id`

## Competitions

The Competitions CSV file contains descriptive data on competitions in the database.  There are two types of 
competitions:

* Domestic competitions, which are organized by national leagues or associations
* International competitions, which are organized by confederations


Field Name | Field Description | Mapped to Database
-----------|-------------------|--------------------
Name | Name of competition | `name`
Level | Level of competition in national league system | `level`
Country | FIFA country organizing domestic competition | mapped by Countries to `DomesticCompetitions.country_id`
Confederation | Confederation organizing international competition | mapped by ConfederationType to `InternationalCompetitions.confederation`

Only one field of `Country` and `Confederation` can be populated for each record.  If both fields are defined, the 
record will not be loaded.

## CompetitionSeasons

The CompetitionSeasons CSV file contains descriptive data about the length of league competitions in specific seasons.

Field Name | Field Description | Mapped to Database
-----------|-------------------|--------------------
Competition | Name of competition | mapped by Competitions to `competition_id`  
Season | Season year(s), written as YYYY(-YYYY) | mapped by Seasons to `season_id`  
Start | Monday before first week of matches, written YYYY-MM-DD | `start_date`
End | Sunday of final week of matches, written YYYY-MM-DD | `end_date` 
Matchdays | Number of matches played by each team in competition season | `matchdays`  

## Players

Probably the most important CSV file as players are used to link to financial and statistical data models.  There are
 admittedly a lot of fields, but their purpose is to reduce collisions between records.  So use them!

Field Name | Field Description | Mapped to Database
-----------|-------------------|--------------------
First Name | Official or formal first name | `first_name` 
Known First Name | Commonly known first name of person | `known_first_name` 
Middle Name | Middle name(s) | `middle_name`  
Last Name | Primary surname | `last_name`
Second Last Name | Second surname, usually the mother's surname | `second_last_name`
Nickname | Commonly known name that replaces the full name | `nick_name`
Birthdate | Date of birth, written YYYY-MM-DD | `birth_date`
Name Order | Naming order | Mapped by NameOrderType to `order`
Country | Country of birth or national team | mapped by Countries to `country_id`
Position | Default position(s), separated by [;,:-/] | mapped by PositionType to `primary_position`, `secondary_position`

Here are some examples:

First Name | Known First Name | Middle Name | Last Name | Second Last Name | Nickname
-----------|------------------|-------------|-----------|------------------|---------
Robert  | Bobby | Francis | Kennedy | |
Theodore | Ted |  | Baxter | |
Edson | | | Arantes | do Nascimento | Pelé
Luís | | Carlos | Almeida | da Cunha | Nani

## Acquisitions

The Acquisitions CSV file contains data on the manner in which the player was acquired by the league.  It is 
suggested that the Player CSV file be extended to contain Acquisitions data as the information required to identify 
the player (`player_id`) is already present.

Field Name | Field Description | Mapped to Database
-----------|-------------------|--------------------
Acquisition | Contract or Process by which player entered league | mapped by AcquisitionType to `path`
Year | Year in which player entered league | mapped by Years to `year_id`
Round | Draft round in which player was selected | `round`
Selection | Absolute selection number of player | `selection`

## Salaries

Field Name | Field Description | Mapped to Database
-----------|-------------------|--------------------
Team Symbol | Club abbreviation | mapped by Clubs to `club_id`  
Last Name | Second name in full name, or nickname | mapped by Players to `player_id`
First Name | First name(s) in full name, blank if nickname used | mapped by Players to `player_id`
Base | Base salary in dollars/cents | `base_salary`
Guaranteed | Average guaranteed salary in dollars/cents | `avg_guaranteed`  

## Partials

Field Name | Field Description | Mapped to Database
-----------|-------------------|--------------------
Team Symbol | Club abbreviation | mapped by Clubs to `club_id`  
Last Name | Second name in full name, or nickname | mapped by Players to `player_id`
First Name | First name(s) in full name, blank if nickname used | mapped by Players to `player_id`
Start Term | Week of season in which player arrived | `start_week`
End Term | Week of season in which player left | `end_week`

## Minutes

Field Name | Field Description | Mapped to Database
-----------|-------------------|--------------------
Competition | Name of competition | Not used yet, but will be in future  
Season | Season year(s), written as YYYY(-YYYY) | Not used yet, but will be in future
Last Name | Second name in full name, or nickname | mapped by Players to `player_id`
First Name | First name(s) in full name, blank if nickname used | mapped by Players to `player_id`
Mins | Total minutes played | `minutes`

## FieldStats

Field Name | Field Description | Mapped to Database
-----------|-------------------|--------------------
Full Name | Full name of player | mapped by Players to `player_id`
Team | Player's team | mapped by Clubs to `club_id`
Competition | Name of competition | mapped by Competitions to `competition_id` 
Year1 | Start year of season (YYYY), used to create season name | mapped by Seasons to `season_id`
Year2 | End year of season (YYYY), used to create season name | mapped by Seasons to `season_id`
Gp | Number of match appearances | `appearances`
Sb | Number of substitutions | `substituted`
Min | Minutes played | `minutes`
Yc | Yellow cards | `yellows`
Rc | Red cards | `reds`
Gl | Total goals | `goals_total`
Hd | Total goals by header | `goals_headed`
Fk | Total goals from direct freekick | `goals_freekick`
In | Total goals from inside penalty box | `goals_in_area`
Out | Total goals from outside penalty box | `goals_out_area`
Gw | Total match-winning goals | `goals_winners`
Pn | Total goals from penalty kick | `goals_penalty`
Pa | Total penalty kick attempts | `penalties_taken`
As | Total goal assists | `assists_total`
Dd | Total goal assists from set-pieces | `assists_deadball`
Sht | Total shots made | `shots_total`
Fls | Total fouls committed | `fouls_total`

## GkStats

Field Name | Field Description | Mapped to Database
-----------|-------------------|--------------------
Full Name | Full name of player | mapped by Players to `player_id`
Team | Player's team | mapped by Clubs to `club_id`
Competition | Name of competition | mapped by Competitions to `competition_id` 
Year1 | Start year of season (YYYY), used to create season name | mapped by Seasons to `season_id`
Year2 | End year of season (YYYY), used to create season name | mapped by Seasons to `season_id`
Gp | Number of match appearances | `appearances`
Sb | Number of substitutions | `substituted`
Min | Minutes played | `minutes`
Yc | Yellow cards | `yellows`
Rc | Red cards | `reds`
Wn | Total wins | `wins`
Dr | Total draws | `draws`
Ls | Total losses | `losses`
Ga | Total goals allowed | `goals_allowed`
Cs | Total clean sheets | `clean_sheets`
Sht | Total shots allowed | `shots_allowed`

## LeaguePoints

Field Name | Field Description | Mapped to Database
-----------|-------------------|--------------------
Competition | Name of competition | mapped by Competitions to `competition_id`  
Season | Season year(s), written as YYYY(-YYYY) | mapped by Seasons to `season_id`  
Club Symbol | Club abbreviation | mapped by Clubs to `club_id`  
Club | Club name | mapped by Clubs to `club_id` 
GP | Games played in season | `played`
Pts | Points won in season | `points`

Only one of the `Club Symbol` or `Club` fields can be populated in a single record.

[enums]: https://github.com/soccermetrics/marcotti-mls/wiki/Enumerated-Types
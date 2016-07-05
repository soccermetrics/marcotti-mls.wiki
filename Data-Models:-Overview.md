**Overview** models capture the data that describe the details of football competition to which the match belongs.

Contents:

* [Clubs](#clubs)
* [Competitions](#competitions)
* [Competition Seasons](#compseasons)
* [Countries](#countries)
* [Domestic Competitions](#domestic-comp)
* [International Competitions](#international-comp)
* [Seasons](#seasons)
* [Years](#years)


## [Clubs](#clubs)

The **Clubs** data model contains attributes that describe the football club uniquely.

Attribute | Type | Field Parameters | Description
----------|------|------------------|------------
id | Integer | | Unique ID of club
name | Unicode | 60-char limit | Name of football club
symbol | String | 5-char limit | Shorthand code for club
country_id | Integer | _Foreign Key (Countries)_: FIFA-affiliated country in which club is located
country | Countries | Reference to country object


## [Competitions](#competitions)

The **Competitions** data model contains attributes common to domestic and international competitions.

Attribute | Type | Field Parameters | Description
----------|------|------------------|------------
id | Integer | | Unique ID of competition
name | Unicode | 60-char limit | Name of competition (not including sponsorship)
level | Integer | | Level of competition in league pyramid


## [Competition Seasons](#compseasons)

The **CompetitionSeasons** data model tracks the format of league competitions in specific seasons.

The dates tracked in this model are used to calculate the number of matchweeks in the competition and
determine the length of tenure of players who joined or left a team in mid-season.

Weeks are defined from Monday to Sunday.

Attribute | Type | Field Parameters | Description
----------|------|------------------|-------------
competition_id | Integer | _Foreign Key (Competitions)_: Domestic competition
season_id | Integer | _Foreign Key (Seasons)_: Season of competition
start_date | Date | | The Monday before the first week of matches in the league season
end_date | Date | | The Sunday of the final week of matches in the league season
matchdays | Integer | | Number of matches played by each team in the competition
competition | Competitions | | Reference to DomesticCompetition object
season | Seasons | | Reference to Season object


## [Countries](#countries)

The **Countries** data model captures data on FIFA-affiliated national associations.

Countries, in football, are defined as FIFA-affiliated national associations.  So there are differences between 
countries that have seats in the United Nations and countries that are represented in FIFA.  For example, United 
Kingdom is not a FIFA country, but England, Scotland, Wales, and Northern Ireland are.

Attribute | Type | Field Parameters | Description
----------|------|------------------|-------------
id | Integer | | Unique ID of country
name | Unicode | 60-char limit | FIFA country
confederation | ConfederationType | | FIFA-affiliated confederation of which country is a member

## [Domestic Competitions](#domestic-comp)

Domestic competitions involve club teams, usually in the same FIFA country, competing against either other.

The **DomesticCompetitions** data model is inherited from the **Competitions** model and contains attributes 
specific to domestic competitions.

Attribute | Type | Description
----------|------|-------------
country_id | Integer | _Foreign Key (Countries)_: FIFA-affiliated country that governs competition
country | Countries | Reference to country object

## [International Competitions](#international-comp)

International competitions involve either clubs based in different domestic competitions or national teams.

The **InternationalCompetitions** data model is inherited from the **Competitions** model and contains attributes 
specific to international competitions.

Attribute | Type | Description
----------|------|-------------
confederation | ConfederationType | FIFA-affiliated confederation that governs competition

## [Seasons](#seasons)

The **Seasons** data model captures the start and end years that make up a football season.  These seasons can either
 fall within a calendar year or span two years.
 
Attribute | Type | Description
----------|------|-------------
id | Integer | Unique ID of season
start_year_id | Integer | _Foreign Key (Years)_: Start year
end_year_id | Integer | _Foreign Key (Years)_: End year
start_year | Years | Reference to start year object
end_year | Years | Reference to end year object

### name()

List the year(s) that make up the season.  Seasons within a calendar year will be of form `YYYY`; seasons over two 
years will be of form `YYYY-YYYY`.

This can be used as either a property (which doesn't need the braces), or a query parameter (which does).

### reference_date

This property defines the reference date used to calculate player ages.

Season type | Reference date
------------|---------------
European (split years) | 30 June
Calendar-year | 31 December

## [Years](#years)

The **Years** data model contains a list of years.

Attribute | Type | Description
----------|------|-------------
id | Integer | Unique ID of year record
yr | Integer | Year (unique)



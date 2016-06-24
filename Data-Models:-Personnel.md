**Personnel** models capture data about the participants in the football match -- which for now are the players.  The 
objective is to disambiguate the persons as much as possible and reuse identities as much as possible.

Contents:

* [Persons](#persons)
* [Players](#players)


## [Persons](#persons)

The **Persons** data model contains attributes that are common to the Personnel data models (Players, Managers, 
Referees).

Attribute | Type | Field Parameters | Description
----------|------|---|----------
person_id | Integer | | Unique ID of person
first_name | Unicode | 40-char limit | Given first name
known_first_name | Unicode | 40-char limit | Commonly-known first name
middle_name | Unicode | 40-char limit | Middle name(s)
last_name | Unicode | 40-char limit | Primary surname
second_last_name | Unicode | 40-char limit | Second surname, usually a matronymic
nick_name | Unicode | 40-char limit | Nickname by which player is known **in place of** formal name
birth_date | Date | 40-char limit | Date of birth
order | NameOrderType | | Naming order (default Western)
country_id | Integer | | _Foreign Key (Countries)_: Country of person, either of birth or national team
country | Countries | | Reference to Countries object

### full_name

_Property_. The person's commonly known full name, following naming order conventions.  If a person has a nickname, 
that name becomes the person's full name.  If a person has a commonly known first name, that name replaces the given 
first name in the full name.

### official_name

_Property_. The person's legal name, following naming order conventions and with given first and middle names included.

### exact_age(reference_date)

_Method_. The person's exact age (years + days) relative to a reference date.

Parameters:

* reference_date: Date object of reference date.
 
Returns a ( _years_, _days_ ) tuple.

### age(reference_date)

_Method_ or _expression_.  The player's age relative to a reference date, rounded to the closest year.

Parameters:

* reference_date: Date object of reference date.
 
Returns _years_ integer value.


## [Players](#players)

The **Players** data model inherits from the **Persons** model and contains attributes specific to players.

Attribute | Type | Description
----------|------|----------
id | Integer | Unique ID of player
person_id | Integer | _Foreign Key (Persons)_: Link to person's data record
position_id | Integer | _Foreign Key (Positions)_: Player's default position
person | Persons | Reference to Persons object
position | Positions | Reference to Positions object

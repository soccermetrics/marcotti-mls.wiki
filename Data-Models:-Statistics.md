The **Statistics** models capture summary statistics of participating players and teams in league competitions.

All of the statistics categories are populated by zeroes by default, and must be non-negative integers.

Contents:

* [Common Player Statistics](#commonstats)
* [Field Player Statistics](#fieldstats)
* [Goalkeeper Statistics](#gkstats)
* [League Points](#leaguept)


## [Common Player Stats](#commonstats)

The **CommonStats** data model contains season statistics that are common to all football players.

Attribute | Type | Description
----------|------|-------------
id | Integer | Unique ID of league points record
player_id | Integer | _Foreign Key (Players)_: Player participating in league competition
club_id | Integer | _Foreign Key (Clubs)_: Club participating in league competition
competition_id | Integer | _Foreign Key (CompetitionSeasons)_: League competition
season_id | Integer | _Foreign Key (CompetitionSeasons)_: Season of league competition
appearances | Integer | Total match appearances during the season
substituted | Integer | Number of times a player has been substituted into a match
minutes | Integer | Total number of minutes played over season
yellows | Integer | Total number of yellow cards in season
reds | Integer | Total number of red cards in season
player | Players | Reference to Players object
club | Clubs | Reference to Clubs object
comp_season | CompetitionSeasons | Reference to CompetitionSeasons object


## [Field Player Stats](#fieldstats)

The **FieldPlayerStats** data model inherits from the **CommonStats** model and contains season statistics that are 
specific to field players or goalkeepers who act as field players (e.g. take freekicks or penalties in a match).

Attribute | Type | Description
----------|------|-------------
goals_total | Integer | Total goals scored by player
goals_headed | Integer | Total headed goals scored by player
goals_freekick | Integer | Total goals scored direct from freekick
goals_in_area | Integer | Total goals scored from inside penalty area
goals_out_area | Integer | Total goals scored from outside penalty area
goals_winners | Integer | Total goals scored that placed team in unassailable position
goals_penalty | Integer | Total goals scored from a penalty kick
penalties_taken | Integer | Total penalty kicks attempted
assists_total | Integer | Total goal assists made by player
assists_deadball | Integer | Total goal assists from set-piece plays
shots_total | Integer | Total shots made by player
fouls_total | Integer | Total fouls committed by player


## [Goalkeeper Stats](#gkstats)

The **GoalkeeperStats** data model inherits from the **CommonStats** model and tracks season statistics that are 
specific to goalkeepers.

Attribute | Type | Description
----------|------|-------------
wins | Integer | Total number of match appearances that ended in a win
draws | Integer | Total number of match appearances that ended in a draw
losses | Integer | Total number of match appearances that ended in a loss
goals_allowed | Integer | Total number of goals allowed
shots_allowed | Integer | Total number of shots allowed
clean_sheets | Integer | Total number of clean sheets / shutouts


## [League Points](#leaguept)

The **LeaguePoints** data model contains total matches played and points won in a league competition by a club.  (In 
the case of leagues like Major League Soccer with post-season playoffs, only the regular season is considered.)

Attribute | Type | Description
----------|------|-------------
id | Integer | Unique ID of league points record
club_id | Integer | _Foreign Key (Clubs)_: Club participating in league competition
competition_id | Integer | _Foreign Key (CompetitionSeasons)_: League competition
season_id | Integer | _Foreign Key (CompetitionSeasons)_: Season of league competition
played | Integer | Number of matches played by club
points | Integer | Number of league points won by club (assuming 3-1-0 points system)

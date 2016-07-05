**Financial** data models capture data about player acquisition and finance.

Contents:

* [Acquisition Paths](#acqpath)
* [Partial Tenures](#partials)
* [Player Drafts](#drafts)
* [Player Salaries](#salaries)


## [Acquisition Paths](#acqpath)

The **AcquisitionPaths** data model tracks common data related to the _initial_ entry path of a player into MLS.

Attribute | Type | Description
----------|------|------------
player_id | Integer | _Foreign Key (Players)_: ID of player acquired by MLS
year_id | Integer | _Foreign Key (Years)_: ID of year in which player was acquired by MLS
path | AcquisitionType | Process or contract by which player first entered MLS
player | Players | Reference to Players object
year | Years | Reference to Years object


## [Partial Tenures](#partials)

The **PartialTenures** data model tracks data that describes a player's partial-season tenure with a club.

Attribute | Type | Field Parameters | Description
----------|------|------------------|------------
id | Integer | | Unique ID of player tenure record
player_id | Integer | | _Foreign Key (Players)_: Player who transferred to club in mid-season
club_id | Integer | | _Foreign Key (Clubs)_: Club in which player spent part of season
season_id | Integer | | _Foreign Key (Seasons)_: Season in which player participated
start_week | Integer | start_week > 0 | Starting week of player's tenure during season
end_week | Integer | end_week > 0 | End week of player's tenure during season
player | Players | | Reference to Players object
club | Players | | Reference to Clubs object
season | Seasons | | Reference to Season object


## [Player Drafts](#drafts)

The **PlayerDrafts** data model is inherited from the **AcquisitionPaths** model and contains attributes specific to 
player draft selections.

Attribute | Type | Field Parameters | Description
----------|------|------------------|-------------
round | Integer | round > 0 | Round number of draft selection
selection | Integer | selection > 0 | Absolute selection number of drafted player


## [Player Salaries](#salaries)

The **PlayerSalaries** data model contains salary data for each MLS player given a contract.

Attribute | Type | Field Parameters | Description
----------|------|------------------|-------------
id | Integer | | Unique ID of player salary record
player_id | Integer | | _Foreign Key (Players)_: Player with MLS contract
club_id | Integer | | _Foreign Key (Clubs)_: Club in which player had contract
season_id | Integer | | _Foreign Key (Seasons)_: Season in which player participated
base_salary | Integer | base_salary >= 0 | Base salary of player, in cents
avg_guaranteed | Integer | avg_guaranteed >= 0 | Average annualized guaranteed salary of player, in cents
player | Players | | Reference to Players object
club | Clubs | | Reference to Clubs object
season | Seasons | | Reference to Season object

**Enumerated Types** enforce validation rules within the Marcotti database without having to create extra models or 
ship data files.

The `value` fields are the values of the enumerated types; for example, `ConfederationType.europe` represents the 
UEFA confederation.  

The `name` field represents the string associated with the enumerated type's value.  The `name` is what populates the
 validation fields in the data files that are read into the database.
 
In case the `name` field isn't descriptive enough, the `description` field contains more information.  Most of the 
time, the `name` and `description` fields are the same, so the `description` field is added only where necessary.

* [AcquisitionType](#acquisition)
* [ConfederationType](#confederation)
* [NameOrderType](#name-order)
* [PositionType](#position)


## [Acquisition Type](#acquisition)

The **Acquisition** enumerated type describes the manner in which Major League Soccer players entered the league.

Value                | Name                   | Description
---------------------|------------------------|-------------------------------
inaugural_draft      | Inaugural Draft        | Inaugural player draft (1996 season)
college_draft        | College Draft          | College player draft
supplemental_draft   | Supplemental Draft     | Supplemental player draft
super_draft          | SuperDraft             | SuperDraft
waiver_draft         | Waiver Draft           | Waiver draft
inaugural_allocation | Inaugural Allocation   | Inaugural allocation (1996 season)
allocation           | Allocation             | Allocation signing
designated           | Designated Player      | Designated Player Rule
developmental        | Developmental Contract | Developmental player contract
discovery            | Discovery Player       | Discovery player contract
domestic             | Domestic Signing       | Domestic player contract
emergency            | Emergency Loan         | Emergency Loan
foreign              | Foreign Signing        | Foreign player contract
homegrown            | Homegrown Player       | Homegrown Player Rule
loan                 | Loan                   | Loan signing
project40            | Project-40 Allocation  | Project-40 allocation
weighted_lottery     | Weighted Lottery       | Weighted Lottery


## [Confederation Type](#confederation)

The **Confederation** enumerated type describes the name of the international football confederation.

Value | Name | Description
------|------|-------
africa | CAF | Confederation of African Football
asia | AFC | Asian Football Confederation
europe | UEFA | Union of European Football Associations
north_america | CONCACAF | Confederation of North, Central American, and Caribbean Association Football
oceania | OFC | Oceania Football Confederation
south_america | CONMEBOL | South American Football Confederation
fifa | FIFA | International Federation of Association Football


## [Naming Order Type](#name-order)

The **Name Order** enumerated type describes the naming order conventions for people's names.

Value | Name | Description
------|------|-------
western | Western | Western order (`first` `last`)
middle | Middle | Western order with middle name (`first` `middle` `last`)
eastern | Eastern | Eastern order (`last` `first`)


## [Position Type](#position)

The **Position** enumerated type describes the categories of football player positions.

Value | Name | Description
------|------|-------
goalkeeper | GK | Goalkeeper
defender | D | Defending positions
midfielder | M | Midfield positions
forward | F | Forward positions
unknown | U | Unknown player position

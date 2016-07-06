Welcome to the **Marcotti-MLS** wiki!

Marcotti-MLS is part of the Marcotti family of football database schemas created by Soccermetrics.  Marcotti-MLS
databases capture statistical data for football research activities unique to Major League Soccer (MLS).  It's a 
little different from other Marcotti database schemas in that it doesn't capture data at a match level; rather, it is
primarily a player acquisition and financial database with season-level player and team statistics thrown in. 


## The Name

Yes, the Marcotti data schemas are named in honor of football pundit Gabriele Marcotti.  The project has nothing to 
do with him, but [he did appreciate the gesture.](http://www.soccermetrics.net/vanity-alert/thank-you-gabriele-marcotti)


## Why Marcotti-MLS?

On the field of play, Major League Soccer is similar to other soccer leagues around the world, but off the field it is 
unique in its organization and operations.  There is a wide and complex collection of rules and procedures that 
govern the acquisition of talent into the member teams.  At the same time, there is much greater transparency in the 
compensation of the players than overseas leagues, which is in line with other North American sports leagues.  

Because of these practices, it is possible to perform the kind of research on talent acquisition and finance in 
football that is more difficult or impossible otherwise.  As always, collecting and organizing the data are critical 
issues, and it's desirable to collect data once and access it multiple times and in multiple ways.     


## The Current Marcotti-MLS Schema

The Marcotti-MLS schema is derived from scripts used to define databases that supported research projects on MLS 
finance.  The database tables were redefined as classes in Python using the SQLAlchemy database library and 
additional data models were copied from other Marcotti schemas in order to capture other entities (competitions, 
player and team statistics).  

SQLAlchemy's access and query methods allows us to focus more on developing higher-level tasks in support of research
projects.  The data models also allow us to write test suites more easily.  

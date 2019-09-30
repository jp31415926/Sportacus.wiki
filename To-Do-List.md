# TODO list
Last updated June 24, 2015

## Before Fall

- add region filter to schedule search
- remove mobile providers
- add team page with team info and schedule when user clicks a team
- add location page with schedule and link to map
- Add checkbox to official game report to flag that report needs to be sent to admin.

## Shorter term goals

- fix CSV import!
- Create Team and Game import pages so anyone with access can import!
- add cut and paste import (paste into text field tab-delimited table
- standardize user access and rights so scheduler users can edit their region games only
- separate coach and official info from user entity
- automatically email schedule changes to others (maybe any user that chooses to signup for alerts)
- add admin note area to referee entity
- improve search (closer to Google; single line entry with attributes)
- Change alert on game change to ask if you want to alert and who (checkboxes maybe).
- Add coach entity (optionally associated with a user)
- Settings for tournament point system: points awarded for win, loss, tie, forfeit, each goal, player sendoff, coach sendoff, per-game goal max, per-game point max.

## Long term goals

- Add POC to age groups - requires separate age groups for each region!
- separate users from roles
- Remove security system roles and instead use my own implementation
- optionally make official be able to request assignment and get approval
- STARTED: Have completely configurable official teams and positions
- Add more detail to official game reports (cards, penalties, etc.)
- Official "comfort level" selection (mark what AgeGroup they are willing to referee).
- assigner can score referee ability (separate from comfort level... referee can't see?)
- official game count restrictions (per day, week, month)
- add messaging system: tracks automatic outgoing emails and allows users to send messages to each other without knowing email addresses.  Also would allow smart alert messages (i.e. if you make multiple changes to the same object within 10 mins, it just sends one email with the end result of all the changes)

- add coach entity (optionally associated with a user)
- add notify options to user: all, my region, my team, my games

- in game edit/create page, have AgeGroup pull-down update the list of teams for team1 and team2 (javascript)

- add availability to officials, teams, and locations
- add availability page that shows locations, games, and referee assignments graphically on one page
- official conflicts (availability, ability, time between back-to-back games)

- add constraints to Teams, Locations, Officials
- constraints includes time (unavailable), team,
- improve conflict detection code so that it doesn't take so long to execute (calculate only when something changes and then cache results)
- Add logging capability to log various actions for tracking (partially done)
- Show change log in game screen
- Add more info to user profile - Add settings page for referees, schedulers, and region owner.

## DONE

- DONE: change referee stuff so we have CR, AR1, AR2 (there is only 2 refs currently for the indoor season).
- DONE: remove game length from Game entity. Instead have it in AgeGroup entity
- DONE: add "region" info (don't restrict to number i.e. "CCA")
- DONE: add region to teams... maybe other places? Location?
- DONE: enter scores (just scores and a text box for notes to start out with)
- DONE: add menu with links to edit Team, Agegroups, Locations, etc. Entities for those that have access
- DONE: calculate and indicate conflicts
- DONE: official conflicts (signed up to multiple games at same time)
- DONE: team conflicts (multiple teams play same time)
- DONE: location conflicts (multiple games at same location and time)
- DONE: game conflicts (game time overlap)
- DONE: make game export use search criteria
- DONE: Track user name in scorecards
- DONE: Add logging capability to log various actions for tracking
- DONE: calculate referee points
- DONE: automatically email schedule changes to coaches (already done for officials) 
- DONE: Tropo removes need for this: DONE: add mobile provider option.
- DONE: Tropo removes need for this: add mobile verify function
- DONE: fix date picker to be optional (click a button next to field to activate)
- DONE: Calculate and indicate conflicts:
    - Official conflicts (signed up to multiple games at same time)
    - Team conflicts (team games overlap)
    - Location conflicts (multiple games at same location and time)
    - Game conflicts (game time overlap)
- DONE: Add support for other positions (mentors, 4th official)


[Home](Home)

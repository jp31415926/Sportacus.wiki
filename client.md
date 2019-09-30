(Last updated on 2015-07-03)

# CSS and Javascript Notes

## CSS class naming conventions

* sportacus-project-game-form
    * sportacus-submit-save
    * sportacus-submit-delete
    * sportacus-submit-clone
    
* sportacus-project-game-form-row For rows of forms

* sportacus-project-game-show     Showing a game
* sportacus-project-game-show-row Show a row


* sportacus-project-game
* sportacus-project-game-team
    * sportacus-project-game-team-slot-SLOT SLOT is home or away
* sportacus-project-game-official
    * sportacus-project-game-official-slot-SLOT SLOT is rf,ar1 etc
    
* sportacus-slot Indicates it's a slot
* sportacus-slot-SLOT Indicates type of slot

So each form type gets a master class.
Individual elements classes would be nested under the form.

## HTML id naming conventions

* sportacus-project-game-ID where ID is the number

Spell out the id to allow for multiple games on one page along with multiple other element types.

Want to be able to swap home and away teams.  
Search for game by id then search for game team by class.

Want to be able to use the game id in a list of games to link to individual game.


    <div id="sportacus-project-game-7878" class="sportacus-project-game">
      <div class="sportacus-project-game-team-home">
        Home Team
      </div>
    </div>

Do CSS selectore support wild card class names?  Yes they do.  
Need to experiment but adding game-team and game-team-home should not be required.
Verify jquery supports as well.

** Need a global prefix defined at least for form types**

** Distinguish between form and a show and a row ??? **
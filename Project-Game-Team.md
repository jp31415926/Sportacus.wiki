(last updated 2015-06-29)

## Adding ProjectGameTeam to Sportacus

Working in project branch which is currently derived from the tests branch.

Start by adding a new bundle.  For now use the Cerad prefix.  Use psr-4 for autoloading.

* Added ProjectGameTeam entity
* Added cerad_project_game_team_load command to update database schema
* Added ProjectGameRepository extends GameRepository
* Added sportacus_project_game_repository_doctrine aervice

Tweaked app\config\config.yml to load app\config\services.yml but left services.yml empty for now

* Scheduler\SchBundle\Entity\Game
    * ORM\Entity(repositoryClass="Cerad\Bundle\ProjectBundle\EntityRepository\ProjectGameRepository")
    * projectGameTeams property
* Scheduler\SchBundle\Entity\Team
    * projectGameTeams property
* ProjectGameRepository has methods 
    * findAllForProjectsWithTeams
    * findAllForProjectsWithProjectTeams

which contrast the two approaches for determining teams associated with a game

ProjectGameRepositoryTest shows how to use the two approaches.

TODO: Figure out how to suppress mapping errors.

==================================================

Adjust Game::getTeam1() to return projectGameTeams['home']->projectTeam;

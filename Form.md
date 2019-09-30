(Last updated 2015-06-30)

# Symfony Form Notes

## The Problem
Dealing with forms can be one of the more complex aspects of web applications.  
The basic problem is that HTML forms only support a flat list of input elements.  
No nested forms, no real arrays, just a simple flat structure.

On the server side your domain objects tend to be object graphs with nested objects and references to other objects.
You not only need to flatten your graph but you also want to deal with validation and custom choice lists.
And it's not just going from your object graph to your HTML form but you need to go in the other direction as well.
Talk about an impedance mismatch.

Fortunately, Symfony has a rich Form component which, **if used effectively**, can solve many of the mapping problems.

Note the weasel words "used effectively". 

As with most powerful tools, Symfony forms can result in code that is very difficult to maintain.
Following some rules might require a bit more work upfront but will result in savings across the lifetime of the project.

## The Rules

1. Class naming conventions
    * Use the suffix **FormType** (instead of Type) for all form type classes
    * Use the suffix **FormSubscriber** for all form subscriber classes
    * Use the suffix **FormFactory** for all form factory classes
2. All form types should be defined as services
3. All child entities should have their own form type defined
4. Use form subscribers to customize a form type based on entity data
5. Use the collection form type when dealing with multiple child entities
9. Write functional tests for all form types

## 1. Class naming conventions

The Symfony documentation suggests using Type as a suffix for form types.  
I don't really care for that because type is a very generic term.
FormType makes things much clearer.

Furthermore, we will often be pairing form types with form subscribers.  
The Symfony documentation does not talk a whole lot about subscribers but subscribers are a key component of writing
effective form code.  They deserve their own explicit naming convention.

It's also not uncommon to create a FormFactory class to encapsulate some of the details on mapping forms to and from requests.
More on this later.

I should also point out that form classes will often start out under Bundle/Form directory.  
I tend to like to group my code more by individual components rather than by type.
I sometimes group all the files related to a specific request action in their own directory.

    Action\Game\GameEdit
      GameEditController
      GameFormFactory
      GameFormType
      GameFormSubscriber
      
The point is that different directory structures are fine.  The key is to have the individual class names be clear.

## 2. Define all form types as services

It's tempting to simply 'new' a form type instead of taking the time to add a few lines to the services file.
The problem is that it then becomes tempting to inject additional information.

    $teams     = $em->getRepository('SchedulerBundle:Team')->findAllByProject($project);
    $agegroups = $em->getRepository('SchedulerBundle:AgeGroup')->findAllByProject($project);
    $editForm = $this->createForm(new GameType(), $entity, array('teams' => $teams, 'agegroups' => $agegroups));

The above pattern should be avoided because it means that you have to build the dependencies before creating the form.
Which means any time you want to use the form types you have to remember to write the dependency code.
Code duplication is something to avoid.
Dependency injection is something that should be handled by the dependency injection container.

Contrast the above with:

    $editForm = $this->createForm('sportacus_project_game_form_type', $game);
    
Crisp and clean.  It's the form type's responsibility to gather the information it needs.

Another reason for using services is that it allows you to nest entities without having to inject their dependencies into parent form types.
In the first example above, **$teams** is being injected into the **game form type**, 
not because the game form type needs it but because the **nested team form type** needs it.
By defining the team form type as a service, the game form type can use it without worrying about what it needs.

Services also allows you to avoid tying your controllers to specific form type classes.  
All you need is the service id and not the full class name.
Makes your code a bit easier to read, maintain and test.

There will be more discussion on how to eliminate dependencies in the form subscriber section.

## 3. All child entities should have their own form type defined

Lets suppose you have a game with two teams.  Each team has a name and a score.  
It's tempting to just shove the team attributes into the game.  After all, it's ony two teams and it's only two properties.
But complexity tends to grow.  
You might want to add more team properties.  
You might have jamboree type games with more than two teams.
You might have other forms where you need to edit teams which means duplicating the form type code.

Automatically making a form type entity for each type of entity can avoid many of the above headaches.
It forces you to focus on the specific entity.
It's easy to add additional properties.
It makes sharing the form type code with other forms much easier.
It's easier to test.

## 4. Use form subscribers to customize a form type based on entity data

Form subscribers are not documented and promoted nearly as well as they should be.  
It's why form code often feels like it was hacked together.

    $ageGroups = $em->getRepository('SchedulerBundle:AgeGroup')->findAllByProject($game->getProject());
    $editForm = $this->createForm(new GameType(), $entity, array('teams' => $teams, 'agegroups' => $agegroups));
    
The reason you see stuff like the above code is that the choice list for age groups is dependent on the specific
game entity being passed to the game form type.  No problem, just do the query in your form builder.  
Except that the form builder only knows about the **entity class** and not the **entity instance**.

Gaining access to the entity instance is one job for form subscribers.

    // Connect a subscriber to your form type
    class ProjectGameFormType extends AbstractType ...
    public function buildForm(FormBuilderInterface $builder, array $options) ...
      $builder->addEventSubscriber(new ProjectGameFormSubscriber($builder->getFormFactory(),$this->ageGroupRepository));
    
    // The subscriber listens for specific form events
    class ProjectGameFormSubscriber implements EventSubscriberInterface ...
    public static function getSubscribedEvents()
    {
      return array(FormEvents::PRE_SET_DATA => 'preSetData');
    }
    public function preSetData(FormEvent $event)
    {
      // Extract the entity here
      $projectGame = $event->getData();
      if (!$projectGame) return;

At this point we now have access to game entity.  Note that we always check to verify we have one.  
For reasons I have never fully understood, PRE_SET_DATA is always fired twice.
The first time has no entity.  The second time does.  Just one of those quirks.

Now that we have our entity we can do our query and build a form element.

    $project = $projectGame->getProject();
    $ageGroups = $this->ageGroupRepository->findAllByProject($project);

    $form = $event->getForm();

    $form->add($this->formFactory->createNamed('agegroup', 'entity', null, [
      'class' => 'Scheduler\SchBundle\Entity\AgeGroup',
      'empty_value'     => null,
      'required'        => false,
      'auto_initialize' => false,
      'choices'         => $ageGroups,
    ]));

The syntax for creating a form element using the form factory is similar to what is used in the form builder 
but does require a null as the third argument. Again, just one of those things.

So now we can create form elements based on the entity itself.  
This will become very handy when more complex logic is required such as for presenting choices based on 
specific user roles or entity workflow.

## 5. Use the collection form type when dealing with multiple child entities

Let's suppose you have a game entity with multiple officials attached to it.  
You could try setting a limit on the max number of officials and just create a form element for each official.
But using a collection means only one line is needed in your form builder.

    class ProjectGameFormType extends AbstractType ...
      ->add('projectGameOfficials', 'collection', ['type' => 'sportacus_project_game_official_form_type'])

How to control the order in which the game officials will appear in the form view is not intuitive.  
The collection form system has a tendency reorder the entities.
I have read that this reordering is done based on entity id but that does not always seems to be the case.

Use the finishView method to order your child view elements when ordering is important:

    class ProjectGameFormType extends AbstractType ...
    public function finishView(FormView $view, FormInterface $form, array $options)
    {
      usort($view->children['projectGameOfficials']->children,function($c1,$c2) {
        $slot1 = $c1->vars['data']['slot'];
        $slot2 = $c2->vars['data']['slot'];
        $sort1 = ProjectGameOfficial::$slotMap[$slot1]['sort'];
        $sort2 = ProjectGameOfficial::$slotMap[$slot2]['sort'];
        if ($sort1 < $sort2) return -1;
        if ($sort1 > $sort2) return  1;
        return 0;
      });
    }

Accessing the child view elements and the actual child entities is a bit strange but once you have the pattern then it becomes straight forward.

## 9. Write functional tests for all form types

Guess I'll have to confess that learning how to write tests for form types is still on my todo list.
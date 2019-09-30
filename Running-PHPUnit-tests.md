# Running PHPUnit tests

## Installation

    # composer.json
    "require-dev": {
      "sensio/generator-bundle": "~2.3",
      "phpunit/phpunit": "~4.7",
      "symfony/phpunit-bridge": "^2.7"
    },
    
This causes composer to load everything you need to run phpunit with symfony.
The phpunit manual shows how to install phpunit globally but there really is not much point.

    # Verify the executable is properly installed
    bin/phpunit --version
    
## All tests

    bin/phpunit -c app
    
The -c app tells phpunit to look in the app directory for configuration file phpunit.xml.dist.
As configured out of the box, phpunit will search all of your bundle's tests directories for php files
ending in Test and will execute any methods which start with 'test'.

If you run this on the master branch you will see .EEE.F....FFFFFFFF......FFFFFFF followed by a bunch of warnings.
This is because the generated test files don't actually have any tests in them.  
At least I assume they were generated.  Eventually we will want to add at least one fake test to each file.

I also noticed that one of my api tests tries to write to app/data.  
Hence the EEE stuff.
Something to fix later.  

## One test

    bin/phpunit -c app "src\Scheduler\SchBundle\Tests\Controller\PageControllerTest"
    
Now you are just running a single test suite.  Note that you still need the -c app for things like autoloading and other config options.
You also need the double quotes if you are using back slashes.

## Some tests

    cp app/phpunit.xml.dist app/phpunit.xml
    edit app/phpunit.xml
    <testsuites>
        <testsuite name="Project Test Suite">
            <file>../src/ProjectBundle/Tests/EntityRepository/ProjectGameRepositoryTest.php</file>
            <file>../src/Scheduler/SchBundle/Tests/Controller/GameControllerTest.php</file>
            <file>../src/Scheduler/SchBundle/Tests/Controller/PageControllerTest.php</file>
            <!--
            <directory>../src/*/*Bundle/Tests</directory>
            <directory>../src/*/Bundle/*Bundle/Tests</directory> -->
        </testsuite>
    </testsuites>
    bin/phpunit -c app
    
Typing out the test path get's old real quick.  And quite often you want to run several tests.  
PHPunit first looks for app/phpunit.xml.  If not found then phpunit.xml.dist is used.  
phpunit.xml is never checked in to source control.  
You can use it to select exactly which tests to run depending on what you are doing.

So now we can run whatever tests we want from a console window.

## From PhpStorm

Switching between an IDE and a console window for running tests also get's old real fast. 
PhpStorm lets you run tests from within the ide with the push of a button.  

Note: NetBeans has similar capability but I could never get it to only run a set of tests.  
It would always run all the tests or just one.  Probably operator error but PhpStorm works as expected.

### Settings => Languages & Frameworks => PHP

Select the php interpreter.  You probably only have one of your system and I don't really know why PhpStorm
does not select it by default but it doesn't.  Check this screen whenever you get "php executable not configured" type messages.

### Settings => Languages & Frameworks => PHP => PHPUnit

Check the "use custom autoloader" box and point it to app\autoload.php
PhpStorm uses this to find where phpunit is installed.
Leave the test runner stuff unchecked and blank.

### Specific test configuration

On your top tool bar you should have a right pointing green arrow run button.  
To the left of it is an empty list of test configurations.

* Pull down the list and select "Edit Configurations"
* Then press the green plus sign and select PHPUnit from the choices presented
* Enter a name, PHPUnit is fine for now, the name will show up on the tool bar next to the green run button.
* For scope, check "defined in the configuration file"
* Check the "use alternate configuration file" and point the file to app/phpunit.xml

And that should be it.  From the toolbar, select your configuration and press the green run button.  
With luck you will see some new windows pop up showing your test results with pretty colors and links to any errors.

## Other Run configurations

Be aware that you also configure and run other commands such as symfony console commands using the same edit configuration menu.
Very handy for things like doctrine:schema:update or maybe testing schedule imports and what not.  
In general, to more you can do without hitting the F5 button your browser the better.

## Using XDebug

I have never configured the debugger for PhpStorm but by all means figure out how todo it and post a wiki page.
I imagine that being able to set break points will be quite nice.

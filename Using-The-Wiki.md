(needs to be updated for GitHub, if it applies at all)

# Using the Wiki

While you can edit the wiki pages on line it's also possible (and probably recommended) to simply clone
the wiki repository and work offline. It's possible to clone directly inside the real project.

    cd sportacus
    git clone https://ahundiak@bitbucket.org/jp31415926/sportacus.git/wiki
    cd wiki
    
The .gitignore file has been updated so /wiki is ignored. This should prevent users from inadvertently checking in wiki files.
Git commands done under the wiki directory will only impact the wiki files.

Not sure if this is the best approach or not. Might be better to clone it into it's own directory to avoid any chance of git conflicts.
Need to try both approaches.

PhpStorm has a markdown plugin which allows syntax highlighting and previews directly from the editor.
Does not seem to have helper functions to make it easier to use markdown. 

The preview will show links if they are entered as shown on the home page.

It is recommended that you use dashes to make descriptive file names instead of spaces.  
File names with spaces can be difficult to manage under Linux systems.

A hash gives you a page title. Multiple hashes gives you smaller headers.

Indenting 4 spaces gives you a code block.

A dash gives you a list item

Using square brackets and the file name will create a link.  Use parenthesis around the description. See the home page for examples.

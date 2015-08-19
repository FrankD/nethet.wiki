### Use git-svn to update Bioconductor SVN repository


    git checkout devel 

to switch to the devel branch of the github mirror. (use release-X.X for release branches)

    git svn rebase [--username name]

to get the latest SVN changes.

    git merge master --log 

to merge your changes from the master branch.

    git svn dcommit --add-author-from 

to sync and commit your changes to svn. You may be prompted here for your SVN username and password.

    git checkout master
    git merge devel

to merge any changes from the svn back into the master branch.

### Installing the package from github

Use the following commands in R:

    library(devtools)
    install_github('FrankD/NetHet/nethet_0.99.0/')

### Building the package

In R, from nethet/ directory: `roxygenise()`

In bash, from top-level directory: 

    R CMD check nethet
    R CMD build nethet --force-biarch

In R, from top-level directory: 

    library('BiocCheck')
    BiocCheck('nethet_version_num.tar.gz')

### Sweave and knitr in Emacs

Open file.Rnw using Emacs, and open R session

M-n s for Sweave (step 1)  M-n r for knitr
M-n P for pdflatex (step 2)


### Use devtools to develop package

https://github.com/hadley/devtools

http://adv-r.had.co.nz/

### Typical workflow
make some change to a function in /R folder
    
    library(devtools)
    load_all(‘nethet’)
    document(‘nethet’)
    check(‘nethet’)
    build(‘nethet’)

### S3 Class System

Described in detail [here](http://adv-r.had.co.nz/OO-essentials.html). 


    > foo <- list(a=1, b=2)
    > class(foo) <- 'FancyClass'
    > foo
    
    $a
    [1] 1

    $b
    [1] 2

    attr(,"class")
    [1] "FancyClass"

Then `print(foo)` should call `print.FancyClass` (if it exists).

### Potential error messages

`> load_all('nethet')`

Loading nethet
Error in dyn.load(dllfile) :
 unable to load shared object '/home/nicolas/Dropbox/nki/projects/NetHet/nethet/src/nethet.so':

In this case you have to delete all files in /src folder but not the file ending with .c!

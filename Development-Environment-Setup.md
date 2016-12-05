### Install Git
GitHub is the source code repository for us. When we create a piece of code, we could "commit" the code into this repository. Other people will be able to "get" this by updating the code from the repository.

Git is the software utility GitHub (and many other repositories) uses. Use [this link](https://git-scm.com/downloads) to download and install git.

After installed git, you should be able to run the command line

> $ git version

> git version 2.9.3 (Apple Git-75)

Now you could download the funbots repository to your local computer. First, create your working directory, such as ~/git/funbots, cd to that directory and do:

> git clone https://<your user id>@github.com/melvinma/funbots.git funbots

Now, you should be able to see ~/git/funbots/funbots.

### Use Git
You should be able to simply use the following commands (there are many more if you have time to learn):

> git pull origin master ## get the latest code from source.

> git status . ## check the status of the files

> git add <file> ## add a file to the staging area

> git rm <file> ## remove a file from the staging area

> git commit -m "<message>" ## commit a change to the local repository

> git push orgin master ## push the changes to the GitHub, now your friends could see them

### Install Python Editor (IDE): Atom
[Here](https://www.youtube.com/watch?v=uve1tjVIQ6c) is a good video about the installation. Just install Atom, enable autosave, then install atom-runner package. For mac, we need to do this one additional step in the configuration:


>      'runner':

>        'scopes':

>          python: "python3"


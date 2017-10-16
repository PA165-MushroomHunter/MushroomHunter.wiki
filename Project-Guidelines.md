# Repository rules

* Direct pushing to ``master`` branch in the main project is disabled - use pull requests to submit your changes.
* Keep pull requests small: 1-2 commits, **one issue** per pull request, however small.
* Pull with rebase in your fork (eliminates many unnecessary merge commits).
* Travis CI is set up in the main project. The project will be verified for each pull request (build, tests).
* **If you want and have the time, review pull requests of others**. 
* Things that need to be done are specified in [Issues](https://github.com/PA165-MushroomHunter/MushroomHunter/issues). When you pick a task, register yourself for it. 
* If you commit something right that would make Travis fail (e.g. unit tests for things that are not implemented yet), comment them out. 
* When you implement things others have been waiting for, uncomment the code (unit tests).
* Write javadocs and use the ``@author`` tag (required in the assignment).

# Working on issues

Work in your own **fork** of the main project.
1. Create a _feature branch_ for each thing you want to change or add (``git checkout -b branch_name``).
2. (Optional, but recommended if you know how) When you are finished with the issue, clean up the feature branch (``git rebase -i HEAD~NUMBER``).
3. Create a pull request in the main project
4. Wait for review, resolve issues if necessary. If everything is okay (Travis + reviews), the pull request will be _merged_.

# Working with a project fork
## General
* Keep your ``master`` clean (up to date with the main project ``master``)
* Update your feature branches often from the main repository (ideally using rebase).
* In this setup, ``origin`` is your fork and ``upstream`` is the main project.

## Setup
* Fork the original project from [here](https://github.com/PA165-MushroomHunter/MushroomHunter) (button in the upper right corner).
* Clone your fork to your computer : ``git clone github.com/me/my_fork.git`` 
* (Optional): set up SSH for your account
* add a repository to pull from (the master repository): 
  - ``git remote add upstream git@github.com:PA165-MushroomHunter/MushroomHunter.git`` (SSH version)
  - ``git remote add upstream https://github.com/PA165-MushroomHunter/MushroomHunter.git`` (HTTPS version)

## Usage
* Pull from the main repository:
  - ``git pull --rebase upstream master`` (+ resolve any conflicts)
* Push to your own repository:
  - ``git push origin feature_branch_name``  

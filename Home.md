Welcome to our CS410 course project wiki!

# Project setup

* clone the repo
`git clone https://github.com/nfreundlich/CS410_CourseProject.git`

* check branches
`git branch -a`

* select your branch
`git checkout nfr`

* add new file/files to git
`git add <filename> `

* check status
```
$ git status
On branch nfr
Your branch is up to date with 'origin/nfr'.

Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	new file:   readme.md
```

* git commit
```git commit -m 'Created annotated data folder and readme file'```

* push changes to perso branch on master
```git push origin```

* when happy with local dev and want to merge into 'dev' branch, on github select "New pull request"

* make sure that base:dev <-- compare:<yourbranch>

* wait for review

* from github, 'merge'

# Create our [pypi](https://pypi.org/manage/projects/) package
Documentation [Packaging](https://packaging.python.org/tutorials/packaging-projects/).
[Pypirc](https://dzone.com/articles/executable-package-pip-install) 
[setup.py] (https://packaging.python.org/guides/distributing-packages-using-setuptools/#setup-cfg)

Upload tricks:
* create file ~/.pypirc
* run these commands
```
python setup.py sdist bdist_wheel
python -m twine upload dist/* --skip-existing
```

# How to check new versions of same module in python console
```
import imp
imp.reload(hw_nfr_cs410_pip_test)
```

# If you want to deploy a new version (in this project)
* edit setup.py, and change at least the version:
```
setuptools.setup(
    name="feature_mining",
    version="0.1.1",
    ... ... )
```
* launch ./update_pip.sh

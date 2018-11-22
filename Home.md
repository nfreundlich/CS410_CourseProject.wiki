Welcome to the Dummy_CS410 wiki!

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

Check pip version and python.
```
python -V
python -m pip --version
```

Make sure you have the latest versions of setuptools and wheel installed.
**Remark**: in PyCharm, you can install from 'settings, interpreter', to be sure that installation is done in your venv.
```
python -m pip install --user --upgrade setuptools wheel
```




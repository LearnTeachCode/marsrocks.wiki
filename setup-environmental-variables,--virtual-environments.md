When developing and deploying a web app, different environments (local machine, live site) need different configurations (passwords, database names, etc). We can use environmental variables to setup the different environments.  Here are two options to set up environmental variables: easy way with autoenv or harder way with virtualenvwrapper.

You need to use a text editor to edit these files. In this demo, I'm using atom, but you can use any text editor.

## Easy way using autoenv

#### Part 1. Only do this once.

1) Download [autoenv](https://github.com/kennethreitz/autoenv).

```
$ git clone git://github.com/kennethreitz/autoenv.git ~/.autoenv

$ echo 'source ~/.autoenv/activate.sh' >> ~/.bashrc
```
#### Part 2. Do this for every project.

1) create .env file in the root directory of the project.

```
$ cd <path/to/project>

$ touch .env
```

open the .env file.

```
$ atom .env
```

Put environmental variables into the .env file, then save the file.

```
export VARIABLE_NAME="value"

```

2) reload shell

```
 source ~/.bashrc
```

3) type `y` when you  will see a message like:

```
autoenv: This is the first time you are about to source /path/.env:

autoenv: Are you sure you want to allow this? (y/N)
```

## More complex way using virtualenv and virtualenvwrapper

#### Part 1. Only do this once.

1) install [virtaulenv](https://github.com/pypa/virtualenv) and [virtualenvwrapper](https://bitbucket.org/dhellmann/virtualenvwrapper/)

```
$ pip install virtualenv
$ pip install virtualenvwrapper
```

2) setup virtualenvwrapper

create directory that will contain the virtual environments

```
$mkdir ~/.virtualenvs
```

Open your .bashrc file.

```
$ atom ~/.bashrc
```

Put this stuff into the .bashrc file, then save the file.

```
export WORKON_HOME=~/.virtualenvs
source /usr/local/bin/virtualenvwrapper.sh
```

reload shell

```
 source ~/.bashrc
```

#### Part 2. Do this for every project.

1) create a virtual environment

find the path to your python

```
$ which python
/path/to/python
```

create a virtual environment. 

```
$ mkvirtualenv --python=/path/to/python <environment_name>

```

You will be automatically switched into the virtual environment and your command line prompt will have the name of the virtual environment.

```
(environment_name) $ 
```

2) setup environmental variables

open the postactivate file.

```
(environment_name) $ atom $VIRTUAL_ENV/bin/postactivate
```

Put environmental variables into the postactivate file, then save the file.

```
export VARIABLE_NAME="value"

```

3) reload virtual environment

```
$ workon <environment_name>
```

## using virtualenvwrapper

list all virtual enviroments

```
$ workon
```

activate virtual enviroments

```
$ workon < environment_name >
```

exit virtual enviroments

```
(environment_name) $ deactivate
```

copy virtual enviroments

```
$ cpvirtualenv < environment_name > < new_environment_name >
```

install packages

```
(environment_name) $ pip install <package_name>
```

list packages

```
(environment_name) $ lssitepackages
```
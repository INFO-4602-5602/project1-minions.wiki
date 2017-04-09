# Project1-Minions Dev Setup

This is the wiki development setup page for project1-minions. Please use this wiki as a reference to setup the project. 

It is highly recommended that you use **[IntelliJ IDEA](https://www.jetbrains.com/student/)** as the primary IDE to develop this project. 

**important:** *You need python 2.7 to work on this project.*
It is highly recommended to use a data science framework like [anaconda](https://www.continuum.io/downloads) or [WinPython](http://winpython.sourceforge.net/)(for windows) to manage your python installation. Also, make sure that you get the correct python version (python 2.7).

**important:** *You need MySql to work on this project*
Please follow this [link](https://www.mysql.com/downloads/) to install MySql on your machine. We use MySql as our backend database. 

This project uses the **flask** micro web development framework. You can read about flask [here](http://flask.pocoo.org/).  
When we set up flask a project, there is a lot of [boilerplate code](https://www.wikiwand.com/en/Boilerplate_code) involved. So to save time, we use an existing implementation and build on top of it. For your reference, the boilerplate flask application, we use for this project can be found (here)[https://github.com/mjhea0/flask-boilerplate]. 

You can find all other requirements for the project under [requirements.txt](https://github.com/INFO-4602-5602/project1-minions/blob/master/requirements.txt).

Do the following steps to setup your development environment:

1. clone the project:

~~~
git clone https://github.com/INFO-4602-5602/project1-minions.git
~~~

2. Open the project using [IntelliJ IDEA](https://www.jetbrains.com/help/idea/2017.1/opening-reopening-and-closing-projects.html).

3. Look for a 'project requirement not satisfied' [notification](https://www.jetbrains.com/pycharm-edu/whatsnew/img/35/requirements.png) to install the dependencies found under requirements.txt. If you have problems
try:

~~~
conda install --yes --file requirements.txt
~~~

4. You can run the server by running the *app.py* file. On IntelliJ, to run a python application you can follow the instructions specified [here](https://www.jetbrains.com/help/pycharm/2016.3/creating-and-running-your-first-python-project.html). 

##Tutorials:

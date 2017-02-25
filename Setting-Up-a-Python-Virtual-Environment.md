1. First we want to use `pip` to install a package called `virtualenv` which we will use to install a specific version of Python and any `pip` modules to any specific project.

To install `virtualenv` run the following command at your command line prompt:
  - `pip install virtualenv`

2. Next we want to use this new utility to create our first `virtualenv`.

To create a virtual environment, take the following steps:
  - `mkdir project`
  - `cd project`
  - `virtualenv venv` #"venv" can be any name you want

You should see something similar to the screenshot below if everything went well.

[[images/virtualenv.png|alt=virtualenv]]


To create a virtual environment with a specific version of Python, use one of the following commands:

  - `virtualenv -p /usr/bin/python2.7 venv`
  - `virtualenv -p /usr/bin/python3 venv`

[[images/virtualenv3.png|alt=virtualenv python 3]]

NOTE: That version of Python _must_ be installed in the path specified and can be other versions as well

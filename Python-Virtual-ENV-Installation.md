# Virtual ENV

As per definition is given in https://docs.python.org/3/tutorial/venv.html

It is not possible for one Python installation to meet the requirements of every application. If application A needs version 1.0 of a particular module but application B needs version 2.0, then the requirements are in conflict and installing either version 1.0 or 2.0 will leave one application unable to run.

The solution for this problem is to create a virtual environment, a self-contained directory tree that contains a Python installation for a particular version of Python, plus a number of additional packages required by the Application.

To Install install virtualenv using pip3

`sudo pip3 install virtualenv`

And on Windows, start a command prompt with 'run as administrator' and simply use

`pip3 install virtualenv`

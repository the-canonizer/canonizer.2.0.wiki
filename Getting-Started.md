# Configure the Testing Framework

Ok, so you are here, Assuming that you already cloned the canonizer.2.0 git repository and also you have your own branch checked out.

Under the root directory, there is a folder selenium_tests. 

* Go the folder selenium_tests.
* Under selenium_tests, there is another folder WebDrivers which have the chrome drivers for Linux and Mac OS.
If you want, please download for windows under the same folder.
* From the command line, run `python3.6 -m venv testEnv`. This commands creates the virtual environment for python 3.6. A new folder testEnv is created.

**Unix and MAC OS**
* Activate the Virtual Environment `source testEnv/bin/activate`. This activates the virtual environment, this is entirely separate from the python installed globally.

**Windows**

* Activate the Virtual Environment `testEnv\Scripts\activate`.

---------------------------
* Open the Project folder in any of your favorite IDE's. (PyCharm Recommended)
* Now you are ready to run the tests.
* Execute main.py python program, It executes the test cases.

`deactivate` once you are finished with the testing. The deactivate command exits the Python Virtual Environment.





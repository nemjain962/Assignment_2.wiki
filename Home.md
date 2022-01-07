The assignment has been implemented in using selenium and python through pytest test engine.
The project can be cloned from below mentioned git repository: 
https://github.com/nemjain962/Assignment_2.git

To get execute the code please follow below instructions :
download and install Python 3.9.x
download and install GIT
download and Install Pycharm IDE

Open Pycharm and follow below steps to clone the project from git repository:
    1. Projects → Get from VCS
    2. Select Git from Version Control and enter following repository url and local directory and click Clone button.
                https://github.com/nemjain962/Assignment_2.git
    3. Click on Trust Project button
    4. Here the project will get open 
    5. In File menu -> Settings option
    In the settings dialogue box, select ‘python interpreter’ inside Project : <project Name> tab to add following dependencies using ‘+’ button : 
	add pytest
	add selenium
	add webdriver-manager
	add pytest-rerunfailures
    6. To execute the test, open Terminal tab from bottom  and run below command
       pytest -s --reruns 2

Based of given bandwidth, I could have implemented basic framework. Following features still can be added to enhance the framework : 
    • logging module
    • reporting module
    • configuration reader class
    • markers
    • locator management class
    • test data management class
      
      A Screencast of installation and execution is also added in git documentation for your reference.
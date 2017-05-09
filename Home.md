Welcome to the MobileAutomation wiki!
# How each project works
1. **com-github-mobiletest**
   The automation framework, which includes the script executor, test data, log handler, exception, reporting.
2. **com-github-testlibs**
   Project for test cases. In order to use the framework com-github-mobiletest, please extend the class 
   BaseUITest.
3. **com-github-testclient**
   Project for test execution client. It will provide you an easier way to organise your test cases, group test cases into different category then use then whenever you start the test client; Trigger parallel testing or distribute testing on multiple devices, enable you to monitor the execution process and terminate any individual running scripts.   

# Test Client Overview
Run Main class under package com.github.testclient:
![overview](https://drive.google.com/file/d/0BxtH8FlmKI-iSzZXRmV2YU5ZNHc/view?usp=sharing)
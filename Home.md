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
Run Main class under package com.github.testclient, option would be available for Distribute Test or Parallel Test:
![Choose Device and Test Suite](https://github.com/rayzhouzhj/MobileAutomation/blob/master/com-github-testclient/screenshots/Choose%20Device%20and%20Test%20Suite.png?raw=true)

you can simply drag and drop to the test suite table to add test cases from the test cases tree on the left:
![overview](https://github.com/rayzhouzhj/MobileAutomation/blob/master/com-github-testclient/screenshots/overview.png?raw=true)

Better Process Monitoring:
![ProcessMonitor](https://github.com/rayzhouzhj/MobileAutomation/blob/master/com-github-testclient/screenshots/ProcessMonitor.png?raw=true)

Scheduler Service:
![Scheduler](https://github.com/rayzhouzhj/MobileAutomation/blob/master/com-github-testclient/screenshots/Scheduler.png?raw=true)

Click on icon on Data column to parameterise Test Cases:
 ![Test Data](https://github.com/rayzhouzhj/MobileAutomation/blob/master/com-github-testclient/screenshots/Test%20Data.png?raw=true)

Real Time Log Monitoring:
 ![Log Monitoring](https://github.com/rayzhouzhj/MobileAutomation/blob/master/com-github-testclient/screenshots/Log%20Monitoring.png?raw=true)

Click on icon on last column(...) to view detail test steps:
![Test Report](https://github.com/rayzhouzhj/MobileAutomation/blob/master/com-github-testclient/screenshots/Test%20Report.png?raw=true)
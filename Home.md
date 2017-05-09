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
Run Main class under package com.github.testclient, you can simply drag and drop to the test suite table to add test cases from the test cases tree on the left:
![overview](https://lh6.googleusercontent.com/9oYelfMbQamL-8xyMEXcJ7yp8VssL7R4G1xMim4k_5tEMsZGW8QJ7M0zRRrIau8REvaKNrEU=w3360-h1760)

Click on icon on Data column to parameterise Test Cases:
 ![Test Data](https://lh6.googleusercontent.com/nvJHRjsgaD0uVzFX4JpoaQEuGUB4LtMTRGtaMuiihxJgkJxOjZfHfW_3owDR890E3ROyb4LG=w3360-h1760)

Click on icon on last column(...) to view detail test steps:
![Test Report](https://lh6.googleusercontent.com/A-aXTw2VTJmGSzw74okXOCCsYgknaWc7AN1qeTWYV9Wu5M-OC5qSYpep8PjEPRxLqzUn7aeB=w3360-h1760)
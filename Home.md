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
![Choose Device and Test Suite](https://lh5.googleusercontent.com/X5Mt6NrEd6SpIawMmA3lRgSTklw8Q4egveO5ss4xe8BGkLIA1ASsVcftbECbCEhClK3EPmAg=w3360-h1760)

you can simply drag and drop to the test suite table to add test cases from the test cases tree on the left:
![overview](https://lh5.googleusercontent.com/D5IeIQqu_gMVl2Jj3xPb_TxYL2Iuko9NCZHf54ox-KZnNuyvUepTJ5XTrT2esFl9jqkyYA69=w3360-h1760)

Better Process Monitoring:
![ProcessMonitor](https://lh4.googleusercontent.com/7yViacmxBXmHQKN5z75lRgtJ21w8u3Jvri5K6yppmC_RHmWteIs24jPI-gszrjMx7QH6FvLo=w3360-h1760)

Click on icon on Data column to parameterise Test Cases:
 ![Test Data](https://lh6.googleusercontent.com/nvJHRjsgaD0uVzFX4JpoaQEuGUB4LtMTRGtaMuiihxJgkJxOjZfHfW_3owDR890E3ROyb4LG=w3360-h1760)

Real Time Log Monitoring:
 ![Log Monitoring](https://lh4.googleusercontent.com/PGN2zxrD2UMAeFNeg0EF-PRxHGEq0iAgpu7aYTr-57oUT9zc9Xc0Lz67qDE4pm24LcMdG9_k=w3360-h1760)

Click on icon on last column(...) to view detail test steps:
![Test Report](https://lh6.googleusercontent.com/NpzDiBIayRB5F9Yi51X0d5AQYIOdh7bpQjfVqxoJRnm19LjGro8zt7VSpvzo77GzE8Fy2pui=w3360-h1760)
### What is API?
API (Application Programming Interface) is a computing interface which enables communication and data exchange between two separate software systems. Software system that executes an API includes several functions/subroutines that another software system can perform. API defines requests that can be made, how to make requests, data formats that can be used, etc. between two software systems.

### What is API Testing?
API TESTING is a software testing type that validates Application Programming Interfaces (APIs). The purpose of API Testing is to check the functionality, reliability, performance, and security of the programming interfaces. In API Testing, instead of using standard user inputs(keyboard) and outputs, you use software to send calls to the API, get output, and note down the system’s response. API tests are very different from GUI Tests and won’t concentrate on the look and feel of an application. It mainly concentrates on the business logic layer of the software architecture.
![API Testing](https://www.guru99.com/images/1-2015/api_testing.png)

### Difference between API testing and Unit testing
![Unit Testing vs API Testing](https://user-images.githubusercontent.com/10374186/168688653-a33cf12c-9a37-4e5a-9f4d-8cdce4c3e28a.png)

### Best Practices of API Testing
* API Test cases should be grouped by test category
* On top of each test, you should include the declarations of the APIs being called.
* Parameters selection should be explicitly mentioned in the test case itself
* Prioritize API function calls so that it will be easy for testers to test
* Each test case should be as self-contained and independent from dependencies as possible
* Avoid “test chaining” in your development
* Special care must be taken while handling one-time call functions like – Delete, CloseWindow, etc…
* Call sequencing should be performed and well planned
* To ensure complete test coverage, create API test cases for all possible input combinations of the API.

### Types of Bugs that API testing detects
* Fails to handle error conditions gracefully
* Unused flags
* Missing or duplicate functionality
* Reliability Issues. Difficulty in connecting and getting a response from API.
* Security Issues
* Multi-threading issues
* Performance Issues. API response time is very high.
* Improper errors/warning to a caller
* Incorrect handling of valid argument values
* Response Data is not structured correctly (JSON or XML)

### What is Postman?
Postman is a scalable API testing tool that quickly integrates into CI/CD pipeline. It started in 2012 as a side project by Abhinav Asthana to simplify API workflow in testing and development. API stands for Application Programming Interface which allows software applications to communicate with each other via API calls.
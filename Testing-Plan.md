### Front-End
We originally planned to use Jasmine to unit test the front end code, but we ran into issues with Angular2 and its strong reliance on dependency injection. This means that we cannot simply import and run methods as is possible in other object oriented systems.

In ID1 we established difficulties with integration of our different technologies as a substantial risk, and we went forward with our contingency plan. After consulting Dr. Osgood, we decided to create a separate test build which will load the app from a test page instead of the normal entry point. This test page will have its dependencies passed in through the constructor, and will call the `run()` functions that contain sets of unit tests. The assertions thrown in these test classes will then crash the app and print their error messages.


### Back-End
Unit testing for Backend is done by python the unittest module. The Python files, which each define a unique API call, will have a unique unit test scrip associated with them. These scripts will populate the database and then ensure that the API calls are acting properly, or are returning the correct error messages. Testbed from google app engine is used to create a dummy server on which API are tested. We will look into using code coverage tools to assess the validity of our unit tests later in ID3.

A script will be developed which will run all the test files, and report the API calls which are erroneous along with their specific error messages.


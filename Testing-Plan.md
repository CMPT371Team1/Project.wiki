### Front-End
Originally our plan was to have our unit testing of the front end using jasmine, but when implementing it we ran into issues with Angular2 as it is strongly built on dependency injection. 

As one of our initial risks was that some of our frameworks may clash or not integrate smoothly, we decided the best way to find a workaround was to contact Dr. Osgood and get some external input.

After talking with Dr. Osgood we decided to go with a method of having a test build, which would load up the app as normal, but instead of going to the normal main page, it would load up a page that would just import all of the tests we have and run them as this would solve the dependency injection problem we were having.

We've created a page within the app that all of the unit tests will be injected into through the constructor. Within the constructor of the page we will call a `run()` method within the unit testing classes which will run all of the unit tests in that file and throw assertions if any come about.

### Back-End
Unit testing for Backend is done by python unittest module. A parallel class for each API is developed. Each file can be executed. Testbed from google app engine is used to create a dummy server, and then dummy listings and user account are created, on which API are tested. We will try to cover as many nodes and states for our particular API. We might be using coverage, to calculate code coverage percentage. 

A script will be developed which will run all the test files, and report all the API's which are erroneous and also at which line the error has occurred.



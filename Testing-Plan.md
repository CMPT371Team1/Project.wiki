### Front-End
Originally our plan was to have our unit testing of the front end using jasmine, but when implementing it we ran into issues with Angular2 as it is strongly built on dependency injection. 

As one of our initial risks was that some of our frameworks may clash or not integrate smoothly, we decided the best way to find a workaround was to contact Dr. Osgood and get some external input.

After talking with Dr. Osgood we decided to go with a method of having a test build, which would load up the app as normal, but instead of going to the normal main page, it would load up a page that would just import all of the tests we have and run them as this would solve the dependency injection problem we were having.

### Back-End
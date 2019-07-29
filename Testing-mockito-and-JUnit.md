What is the difference between integration test and unit test?

Unit test is used for testing only one small portion of code, so if you go to call some service or repository you should mock the response (using mockito).

The structure of proyect wil be, a carpet for the controllers, other for services and a other more for repositories. The model is not necessary to do test because the model must be clear and it dont have logical code. 


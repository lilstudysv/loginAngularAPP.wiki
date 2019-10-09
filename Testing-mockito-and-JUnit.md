What is the difference between integration test and unit test?

Unit test is used for testing only one small portion of code, so if you go to call some service or repository you should mock the response (using mockito).

The structure of proyect wil be the same that the project.

----------------------
https://semaphoreci.com/community/tutorials/stubbing-and-mocking-with-mockito-2-and-junit
https://martinfowler.com/bliki/TestPyramid.html
--------------

For test End-to-end: (When you testing a complete flow) --> Cucumber, Karate


-----------------------------

Good practises

Example:

Si tienes metodo A y metodo B; B llama A. Poner los test en B para probar A, para asi en caso de que cambie A, te enteres de que estas afectando B.








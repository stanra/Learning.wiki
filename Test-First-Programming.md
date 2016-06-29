# *Test First Programming* 

The core idea is the you should **write the tests before you write the code**.
More precisely : Write Specs -> write test to the specs -> write code to pass the tests

The idea of *Test First Programming* is very close to [[*Test Driven Development*|Test Driven Development]]

## More precise steps

### 1. Think about what you want to do

Basically in this step, you have to figure out the **requirements** and define the **feature**. 

Really need to define the base feature, the core one. Other ideas that always appear should simply be kept for later. The first iteration is the minimal working program. Then add features one step at a time.

### 2. Decide the Interface

Not really deciding the look of the program. It means deciding how will the user interact with product, for all kind of products (lib, api, gui)

Need to make sure that the interface is really good : 
* Does it solve the problem ?
* Is it clean ?
* What are the possible inputs, and are they all really necessary and possible ?
* Is it nice and simple to use it ? 

### 3. Think about how to test it

Need to figure out what can go wrong, how do we know it works, what are the 'critical' parts of the feature.

After this step is a good time for a first review : asking around and meetings to ensure it is nice.

### 4. Write the test cases

Need to write all the tests. Need to make sure that the tests written test the whole 'customer use case' and that every function of the interface is tested at least once.

Writing these test might help discover flaws in the first 3 steps :  
* Test too annoying because the API is 'too complicated'
* Functions that seem to be useless

### 5. Write the code

Write all the code until all the tests written pass. 

While writing the code, need to write down all the things that will need to be tested but were not included in steps 3/4. 

Only write the code to pass the tests. Any new idea of feature should simply be written down somewhere. Now is not the good time.

### 6. Add more tests

Need to add tests for all the stuff that was not included in the tests planned, but was necessary.
In particular, need to be careful that the 'critical' parts are fully tested.

Most tests will directly pass, so need to make sure that they are real tests, and not simply assert True==True. For example, could introduce errors in the code on purpose to test the tests. 

This step is probably the 'difficult' one. Difficult to make sure everything is well tested,  and  how long should be spent on this. 

### 7. Debug
Need to finish the code so that all the tests pass.

## Advantages of *Test First*

* Tests decide for you when you have finished coding --> no adding of unnecessary code
* When the tests are written by the dev himself (and the dev should always test first anyway, even though it is not the formal final software validation) writing the tests beforehand makes it less tied with how the code works.
* Writing the test cases allow to understand better and narrow down the specifications
* It makes sure that you actually test the code. (as opposed to 'hurry on the tests to meet the deadline')



### Q-1 What are Three Golden Rules of TDD?

Ans: 
  The cycle at the heart of TDD is: 
     
     - Write a test
     - Write some code to get the test to pass
     - Refactor the code to be as simple an implementation of the tested featurs as possible
     - Repeat

   Reference Image is bellow : 
![TTD Cycle](https://github.com/sandeeptiwari/RotatingMind/blob/master/tdd_cycle.png)

    - Tests provide feedback regarding
    - Whether the system works
    - If the system is well-structured

By writing the Test first, we get double the benefit. The Exercise of Writing the Tests:

    - Makes us clarify the acceptance criteria for the next piece of work – we have to ask 
      ourselves how we can tell when we are done (design)

    - Encourages us to write loosely coupled components, so they can easily be tested 
      in isolation and, at higher levels, combined together (design)

    - Adds an executable description of what the code does (design)

Whereas Running the Tests :

    Detects errors while the context is fresh in our mind (implementation)
    Let us know when we’ve done enough, discouraging # “gold plating” and unnecessary 
    features (design)
    This feedback cycle can be summed up by the Golden Rule of TDD: “Never write new 
    functionality without a failing test”

=> Taken from : [kitware](https://blog.kitware.com/test-driven-development-tdd-in-a-nutshell-session-0x01/)

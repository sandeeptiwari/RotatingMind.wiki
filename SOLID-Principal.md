In object-oriented computer programming SOLID principal is 5 different principals, to make your application more understandable, maintainable.

### S.O.L.I.D. STANDS FOR:
* S — Single responsibility principle
* O — Open closed principle
* L — Liskov substitution principle
* I — Interface segregation principle
* D — Dependency Inversion principle

### Single responsibility principle : 
Class should have single responsibility, If your class is like User then it has only user related stuffs, And if class like UserDao then it should allow user related CURD operations only.

### Open closed principle : 
Your Application should always open for extension but it should be close for modification. 
Let's say you are developing a parsing application. Application is parsing text, xml and json correctly, now if you want to parse csv file as well, in such scenario your application should be extendable without tinkering existing feature.

### Liskov substitution principle : 
Objects in a program should be replaceable with instances of their subtypes without altering the correctness of that progra
Ex. if any class that expects an object of type Shape should work if a subclass Circle and a subclass Square are passed, without any issue.

### Interface segregation principle : 
Many client-specific interfaces are better than one general-purpose interface.
Ex. Try to keep minimum interfaces as you can. A teacher that also is a student should implement both the IStudent and ITeacher interfaces, instead of a single big interface called IStudentAndTeacher.

### Dependency Inversion principle :
One should "depend upon abstractions, [not] concretions.

Objects should not instantiate their dependencies, but they should be passed to them. For example, a Car that has an Engine object inside should not do engine = new DieselEngine(), but rather said engine should be passed to it on the constructor. This way the car class will not be coupled to the DieselEngine class
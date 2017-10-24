# Things to do before the discussion
## Reading Materials
1. [https://en.wikipedia.org/wiki/Abstract_factory_pattern](https://en.wikipedia.org/wiki/Abstract_factory_pattern) (10 minutes reading)
2. *[Optional]* [The Abstract Factory Pattern](http://www.oodesign.com/abstract-factory-pattern.html) (10 minutes reading)

## Practice Materials
1. Extend the code base of `CheeseCakeFactory` from the [Factory Method Pattern Coding Exercice](https://github.com/zhenyanghua/design-patterns/wiki/Week-04-Factory-Method-Pattern) and Write the minimal code to implement a `DessertFactory` class using **abstract factory pattern** that further abstract the art of dessert making in your favorite language. (20 minutes practice)

> The `DessertFactory` class should have the following features:

* provide a static method that returns a concrete factory class (Abstract Factory).
* each concrete factory class should manage their own type of dessert. (Factory)
* each dessert type class should have their own concrete dessert making implementation. (Domain Implementation)

> [Example](https://github.com/zhenyanghua/design-patterns/tree/master/AbstractFactoryPatternExample/src/main/java/com/leafyjava/tutorials/abstractfactory)

2. Can you write a test for your implementation? (10 minutes)

# Questions to discuss
1. What are the advantages to use a **abstract factory pattern**?
2. What are the common use cases to apply a **abstract factory pattern**?
3. Analyze some program you have designed to identify places where the **abstract factory pattern** would be useful and decide whether the use of the **abstract factory pattern** is justified.
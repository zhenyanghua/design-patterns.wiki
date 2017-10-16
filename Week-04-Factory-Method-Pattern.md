# Things to do before the discussion
## Reading Materials
1. [https://en.wikipedia.org/wiki/Factory_(object-oriented_programming)](https://en.wikipedia.org/wiki/Factory_(object-oriented_programming)) (10 minutes reading)
2. *[Optional]* [Exploring the Factory Design Pattern](https://msdn.microsoft.com/en-us/library/ee817667.aspx) (10 minutes reading)

## Practice Materials
1. Write the minimal code to implement a `CheeseCakeFactory` class using **factory pattern** in your favorite language. (20 minutes practice)

> The `CheeseCakeFactory` class should have the following features:

*. It has a private constructor
*. It only contains static methods.
*. The static method should return a common interface or Abstract class as type that is a super class for all possible returned instance types.
*. The logic of instance creation should not be in the factory class but in the a separate class that extends an abstract class as their common interface.
> [Example](https://github.com/zhenyanghua/design-patterns/tree/master/FactoryPatternExample/src/main/java/com/leafyjava/tutorials)

2. Can you write a test for your implementation? (10 minutes)

# Questions to discuss
1. What are the advantages to use a **factory pattern**?
2. What are the common use cases to apply a **factory pattern**?
3. Analyze some program you have designed to identify places where the **factory pattern** would be useful and decide whether the use of the **factory pattern** is justified.
# Things to do before the discussion
## Reading Materials
1. [https://en.wikipedia.org/wiki/Bridge_pattern](https://en.wikipedia.org/wiki/Bridge_pattern) (10 minutes reading)

## Practice Materials
1. Write a `DepositService` interface that parameterize the `DepositDao` interface of which the implementation of the `DepositDao` could be swapped with a different implementation easily. 

*Advanced* - Bridge Pattern is the corner stone of Dependency Injection technique, could you use Dependency Injection to implement a Bridge Pattern?

> [Example](https://github.com/zhenyanghua/design-patterns/tree/master/AdapterPatternExample/src/main/java/com/leafyjava/tutorials/adapter)

2. Can you write a test for your implementation? (10 minutes)

# Questions to discuss
1. What are the advantages to use a **bridge pattern**?
2. What are the common use cases to apply a **bridge pattern**?
3. Analyze some program you have designed to identify places where the **bridge pattern** would be useful and decide whether the use of the **bridge pattern** is justified.
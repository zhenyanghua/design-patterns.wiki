# Things to do before the discussion
## Reading Materials
1. [https://en.wikipedia.org/wiki/Chain-of-responsibility_pattern](https://en.wikipedia.org/wiki/Chain-of-responsibility_pattern) (15 minutes reading)

## Practice Materials
1. Use chain of responsibility pattern to create a naive security filter chain that will check the following responsibilities in order:
 > 1. If any endpoint matches the request
 >  - *False* - return *Not Found*
 > 2. If the endpoint has any security rules
 >  - *False* - return *Resource*
 > 3. If the request contains any authorization header
 >  - *False* - return *Unauthorized request*
 > 4. If the authorization is approved
 >  - *False* - return *Invalid authorization*
 > 5. return *Resource*
 >
 > Tip - you may create a Helper class to handle some conditional logics
 
> [Naive Security Chain Example](https://github.com/zhenyanghua/design-patterns/tree/master/ChainOfResponsibilityPatternExample/src/main/java)

> Components:
> 1. Handler (Interface for handling requests)
> 2. ConcreteHandler (Handle the request it is the responsibility for or forward it to its successor)
> 3. Client (Initiate the request to a ConcreteHandler object on any part of the chain, in this example, it should start from the the first filter)

# Questions to discuss
1. What are the common use cases to apply a **Chain of Responsibility**?
2. What features are there in the application when you see that you should apply the **Chain of Responsibility** pattern?
# Things to do before the discussion
## Reading Materials
1. [https://en.wikipedia.org/wiki/Prototype_pattern](https://en.wikipedia.org/wiki/Prototype_pattern) (10 minutes reading)
2. *[Optional]* [Prototype Pattern vs others](https://sourcemaking.com/design_patterns/prototype) (5 minutes reading)
3. *[Optional]* [Override Clone Judiciously](http://jtechies.blogspot.com/2012/07/item-11-override-clone-judiciously.html) (15 minutes reading)

## Practice Materials
1. Write the minimal code to implement a `Registry` class using **prototype pattern** in your favorite language. (20 minutes practice)

> The `Registry` class should keep a record of all registered class instances as prototypes so that when an item in the registry is retrieved, a copy of the prototype instance will be created and returned instead of a fresh new instance. For simplicity, assume shallow copy is sufficient for the need. 
> [Example](https://github.com/zhenyanghua/design-patterns/tree/master/PrototypePatternExample/src/main/java/com/leafyjava/tutorials)

2. Can you write a test for your implementation? (10 minutes)

# Questions to discuss
1. What are the advantages to use a **prototype pattern**?
2. What are the common use cases to apply a **prototype pattern**?
3. When should I use **prototype pattern** instead of **factory pattern** or using `new` keyword?
3. Analyze some program you have designed to identify places where the **prototype pattern** would be useful and decide whether the use of the **prototype pattern** is justified.
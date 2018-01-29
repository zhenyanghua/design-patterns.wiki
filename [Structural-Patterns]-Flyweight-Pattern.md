# Things to do before the discussion
## Reading Materials
1. [https://en.wikipedia.org/wiki/Flyweight_pattern](https://en.wikipedia.org/wiki/Flyweight_pattern) (15 minutes reading)

## Practice Materials
1. create a digital song store for selling songs (like iTunes store, etc.). Treat song as flyweight.

> [Song Example](https://github.com/zhenyanghua/design-patterns/tree/master/FlyweightPatternExample/src/main/java)

### Notes for Collaborations
> State that a flyweight needs to function must be characterized as either intrinsic or extrinsic. Intrinsic state is stored in the ConcreteFlyweight object; extrinsic state is stored or computed by Client objects. Clients pass this state to the flyweight when they invoke its operations.

> Clients should not instantiate ConcreteFlyweights directly. Clients must obtain ConcreteFlyweight objects exclusively from the FlyweightFactory object to ensure they are shared properly.

# Questions to discuss
1. What are the advantages to use a **flyweight pattern**?
2. What are the common use cases to apply a **flyweight pattern**?
3. Analyze some program you have designed to identify places where the **flyweight pattern** would be useful and decide whether the use of the **flyweight pattern** is justified.
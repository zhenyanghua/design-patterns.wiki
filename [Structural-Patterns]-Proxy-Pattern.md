# Things to do before the discussion
## Reading Materials
1. [https://en.wikipedia.org/wiki/Proxy_pattern](https://en.wikipedia.org/wiki/Proxy_pattern) (15 minutes reading)
2. [Protection Proxy in C#](https://www.dotnetperls.com/protection-proxy) (15 minutes reading)

## Practice Materials
1. Add a protection proxy layer to the a Plain Old (*) Object class so that all setters in that class are secured by the proxy layer.

> [Protection Proxy Example](https://github.com/zhenyanghua/design-patterns/tree/master/ProxyPatternExample/src/main/java)

> Components:
> 1. Protection Proxy (Check if the caller has the access permissions required to perform a request)
> 2. Subject (A common interface for RealSubject and Proxy so that a Proxy can be used anywhere a RealSubject is expected)
> 3. RealSubject (The real object that the Proxy represents)

# Questions to discuss
1. What are the differences between Proxy, Decorator, Adapter Patterns?
2. What are the common use cases to apply a **proxy pattern**?
3. Which pattern above would you apply if you are to implement an Aspect Oriented Programming utility class?
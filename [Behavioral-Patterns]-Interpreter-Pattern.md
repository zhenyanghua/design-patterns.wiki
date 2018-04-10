# Things to do before the discussion
## Reading Materials
1. [https://en.wikipedia.org/wiki/Interpreter_pattern) (20 minutes reading)

## Practice Materials
1. Use the interpreter pattern to create a expression evaluator that validate if the expression is contained in the context and supports basic logical operands:  `AND` and `OR`

> [Test Example](https://github.com/zhenyanghua/design-patterns/blob/master/InterpreterPatternExample/src/test/java/ExpressionTest.java)

> Components:
> 1. Expression (Interface for the interpreter - Expression Interface)
> 2. Terminal Expression (TextExpression class)
> 3. NonTerminal Expression (And/OrExpression classes)
> 3. Test (ExpressionTest class)

# Questions to discuss
1. What are the common use cases to apply a **Intepreter Pattern**?
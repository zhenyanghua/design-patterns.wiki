# Things to do before the discussion
## Reading Materials
1. [https://en.wikipedia.org/wiki/Command_pattern](https://en.wikipedia.org/wiki/Command_pattern) (20 minutes reading)

## Practice Materials
1. Use the **Command Pattern** to create a naive operation manager that can execute a sequence of operations and undo the last **3** operations. (For beginner player, you may skip the requirement that only undo the last **3** operations, instead, you should undo all of the operations. For the advanced player, you are expected to restrict the manager to only undo the last **3** operations.)
 >
 > Tip - Stack is a useful data structure to keep track of operations. However, to create a fixed size stack, you may consider implementing a custom data structure that uses a double-ended queue.
 
> [Naive Operation Manager Example -- A Document Writer](https://github.com/zhenyanghua/design-patterns/tree/master/CommandPatternExample/src/main/java)

> Components:
> 1. Command (The common interface that has the `execute` and `undo` methods) - `Command`
> 2. ConcreteCommand (The actual command that implements the `Command` interface, and takes a receiver and calls its member methods.) - `WriteCommand`
> 2. Client (The entry class that creates the command and its receiver) - `App`
> 3. Receiver (The class that will be used in a command) - `Document`
> 4. Invoker (The class that invokes a command) - `CommandRunner`
> 5. Stack (The object that keeps track of most recent executed commands. To undo, the stack just pops the last commands and executes its `undo` method.) - `FixedStack`

# Questions to discuss
1. What are the common use cases to apply a **Command Pattern**?
2. What features are there in the application when you see that you should apply the **Command Pattern**?
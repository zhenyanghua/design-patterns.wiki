# Things to do before the discussion
## Reading Materials
1. [https://en.wikipedia.org/wiki/Adapter_pattern](https://en.wikipedia.org/wiki/Adapter_pattern) (10 minutes reading)
2. *[Optional]* [Adapter Pattern in C#](http://www.c-sharpcorner.com/UploadFile/40e97e/adapter-pattern-in-C-Sharp/) (10 minutes reading)

## Practice Materials
1. Write the minimal code to implement a `DataSourceShapefileAdapter` class using **adapter pattern** that wraps a `DataSourceShapefile` class such that the `DataSourceShapefileAdapter` conforms to a common interface `DataSource`. (15 minutes practice)
2. Write the minimal code to implement a `DataSourceGeoJsonAdapter` class using **adapter pattern** that wraps a `DataSourceGeoJson` class such that the `DataSourceGeoJsonAdapter` conforms to a common interface `DataSource`. (5 minutes practice)

> The `DataSource` interface should have the following methods:

* `String getName()`
* `String getProjectionCode()`
* `String getSchema()`

> [Example](https://github.com/zhenyanghua/design-patterns/tree/master/AdapterPatternExample/src/main/java/com/leafyjava/tutorials/adapter)

2. Can you write a test for your implementation? (10 minutes)

# Questions to discuss
1. What are the advantages to use a **adapter pattern**?
2. What are the common use cases to apply a **adapter pattern**?
3. Analyze some program you have designed to identify places where the **adapter pattern** would be useful and decide whether the use of the **adapter pattern** is justified.
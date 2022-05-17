## What is the Composite design pattern?
The Composite is one of the structural design patterns. Its intention described as compose objects into tree structures to represent part-whole hierarchies. Composite lets clients treat individual objects and compositions of objects uniformly.

In the Composite design pattern context, we use two types of nodes — leaf (a component, which has no child components) and composite (a component, which contains one or more child components).

Define an abstract class (interface works as well) that represents both leaf and composite objects uniformly hence letting clients treat every element of the tree structure in the same manner.

## Applicability
The Composite design pattern should be used when you want to represent part-whole hierarchies of objects and you want clients to be able to ignore the difference between compositions of objects and individual objects.

 A general rule of thumb — if you have a set of groups or collections, this is a big indicator that you might be able to use the Composite design pattern. 
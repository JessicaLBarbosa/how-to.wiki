# Design Pattern: Adapters

## What is the Adapter design pattern?
Adapter is a structural design pattern, also known as wrapper. There are two general implementations of Adapter with a different structure — Object and Class adapters. Despite different structure between object and class adapters, they share the same idea of participants (elements or classes used to implement the pattern):
- Target or ITarget defines the domain-specific interface that Client uses;
- Client collaborates with objects conforming to the Target interface;
- Adaptee defines an existing interface that needs adapting (e.g. third-party library);
- Adapter adapts the interface of Adaptee to the Target interface. This is the main node in the pattern, which connects the Client code with the code which wants to be used (Adaptee).

### Object adapter vs Class adapter
To begin with, both object and class adapters are valid implementations of the Adapter design pattern, but their structure is different as well as their advantages and trade-offs. 

- Object adapter relies on object composition to implement a Target interface in terms of (by delegating to) an Adaptee object. The adapter implements the Target operation by calling a concrete operation on the property or instance of Adaptee class.
- Class adapter uses inheritance to implement a Target interface in terms of (by inheriting from) an Adaptee class. This way, the concrete operation from the Adaptee class could be called directly from the implementation of Target operation. 

## Applicability
The adapter design pattern could (and should!) be used when the interface of the third-party library (or any other code you want to use) does not match the one you are currently using in your application. This rule could also be applied when calling external data sources, APIs and you want to wrap and separate the data conversion code from the primary business logic in your program. 

The pattern is useful when you want to use multiple implementations (adaptees) that have similar functionality but use different APIs. In this case, all the “hard work” (implementation) could be done in the Adapter classes, whereas the domain-layer code will use the same interface of the adapters. Also, this code abstraction makes the unit testing of the domain-layer code a little bit easier.

# Design Pattern: Decorator

## What is the Decorator design pattern?
Decorator, also known as Wrapper, is a structural design pattern, which intention is attach additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality.

The Decorator design pattern provides a way of changing the skin of an object without changing its guts — it extends an object’s functionality by wrapping it in an object of a Decorator class, leaving the original object intact without modification.  The pattern helps support one of the SOLID principles — the Open/Closed Principle (classes should be closed for modification, but open for extension).

The decorations (decorator classes) are independent of each other, hey can be composed and chained together to add multiple behaviours.

## Applicability
The Decorator design pattern should be used when you need to add extra responsibilities to objects dynamically (at run-time) without affecting other objects. Since all the decorator objects implement the same interface, they can be used in various combinations and interchanged with each other.

This design pattern is useful when extension by subclassing is impractical or even not possible.

The Decorator design pattern could be simply used to refactor the code base and split components with hard-wired extensions (compile-time implementation dependencies) into separate classes. As a result, code becomes more readable/maintainable (there would be less code in smaller classes) and at the same time more flexible.

# Design Pattern: Factory

## What is the Factory Method design pattern?
Factory Method, also known as Virtual Constructor, belongs to the category of creational design patterns. The intention of this design pattern is described as define an interface for creating an object, but let subclasses decide which class to instantiate. Factory Method lets a class defer instantiation to sub­classes.

That is, the Factory Method design pattern defines an interface for a class responsible for creating an object, hence deferring the instantiation to specific classes implementing this interface. This resolves the issue of creating objects directly within the class which uses them. By implementing the pattern, subclasses can be written to redefine the way an object is created.

This pattern removes the direct binding of application-specific classes into the code. As a result, the code only deals with the interface of specific objects created using factory methods.

## Applicability
The primary purpose of the Factory Method design pattern is to separate product construction code from the code that actually uses that product. As a result, when you need to add a new concrete product, only a new creator subclass should be created which overrides the factory method.

The factory method does not have to create a new instance of the object every single time. So if you want to save some system resources and reuse the already existing object instead of rebuilding it, implementing the Factory Method could be a way to go
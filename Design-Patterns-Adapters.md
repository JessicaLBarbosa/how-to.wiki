## What is the Adapter design pattern?
Adapter is a structural design pattern, also known as wrapper. There are two general implementations of Adapter with a different structure — Object and Class adapters. Despite different structure between object and class adapters, they share the same idea of participants (elements or classes used to implement the pattern):
* Target or ITarget defines the domain-specific interface that Client uses;
* Client collaborates with objects conforming to the Target interface;
* Adaptee defines an existing interface that needs adapting (e.g. third-party library);
* Adapter adapts the interface of Adaptee to the Target interface. This is the main node in the pattern, which connects the Client code with the code which wants to be used (Adaptee).

### Object adapter vs Class adapter
To begin with, both object and class adapters are valid implementations of the Adapter design pattern, but their structure is different as well as their advantages and trade-offs.

Object adapter relies on object composition to implement a Target interface in terms of (by delegating to) an Adaptee object. The adapter implements the Target operation by calling a concrete operation on the property or instance of Adaptee class.

Class adapter uses inheritance to implement a Target interface in terms of (by inheriting from) an Adaptee class. This way, the concrete operation from the Adaptee class could be called directly from the implementation of Target operation.

## Applicability
The adapter design pattern could (and should!) be used when the interface of the third-party library (or any other code you want to use) does not match the one you are currently using in your application. This rule could also be applied when calling external data sources, APIs and you want to wrap and separate the data conversion code from the primary business logic in your program.

The pattern is useful when you want to use multiple implementations (adaptees) that have similar functionality but use different APIs. In this case, all the “hard work” (implementation) could be done in the Adapter classes, whereas the domain-layer code will use the same interface of the adapters. Also, this code abstraction makes the unit testing of the domain-layer code a little bit easier.
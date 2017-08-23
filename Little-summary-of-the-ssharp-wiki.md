# Ssharp wiki-summary: Modeling 
## Word-file:
[Summary.docx](https://github.com/JochenBoellmann/Team_8-Softwareprojekt/files/1245314/Summary.docx)
(The file includes the summary below)
## Summary:
### Components:
### Component State and Subcomponents:
-	Components:
1.	S# models consist of components that represent the real-world components of the actual systems as well as relevant parts of the modeled system's physical environment
2.	S# components are represented by C# classes and component instances are represented by objects
3.	Components usually hide their internal state from other components
-	Range Restriction: 
[Range(0, 5, OverflowBehavior.Clamp)]
    int _count;
-	S# provides the [Hidden] attribute that can be used to mark fields that should not contribute to a component's state
### Ports:
All methods and properties of a component are considered to be either required or provided ports. Ports allow communications between components via port bindings.
-	Provided Ports: A component declares provided ports as regular C# methods or properties. 
Can be virtual, abstract
-	Required Ports: A component declares required ports as regular C# methods or properties with the extern keyword; optionally virtual
-	Port Bindings: Required ports, on the other hand, have no body, hence they cannot be invoked unless they are bound to a provided port
-	Ports are always bound for concrete component instances, never for types
### Component and Port Behavior:
-	Behavior is code that is executed whenever a provided port is invoked
-	Sequential behavior, state machine behavior, nondeterminism
-	Nondeterminism: use Choice-class
-	State Machines: The state machine's transitions are specified in some ports of the component by invoking the Transition method on the StateMachine<T> instance
-	Component Updates: The Component base class declares the virtual Update method that all components can override. During analyses, S# calls the Update methods of all root components

### Fault Modeling:
### Fault Terminology:
-	A fault is activated when it has some influence on the system by somehow affecting its behavior. Faults are dormant until they are activated and become active; they become dormant again when they are deactivated.
-	S# only considers fault activations. Fault activations are implicit in a S# model
-	In S#, fault propagations are not explicitly modeled
-	Faults and Fault Effects:
1. A S# Fault can represent any kind of fault, in particular (and most commonly) external hardware faults caused by nature
1. Fault activation results in fault effects that change the internal state or behavior of the affected components, thereby causing an error
-	Errors exist only at runtime. Such errors can propagate through the component, causing other errors
-	Eventually, an error can result in a failure, where the error manifests itself in a way that is externally observable. The way a component fails is called a failure mode
-	Transient faults, for instance, are activated and deactivated completely nondeterministically, whereas permanent faults, while also activated nondeterministically, never become dormant again. S#'s standard library includes the types TransientFault and PermanentFault that model these two kinds of fault persistence
-	There can be multiple fault effects affecting the same component port. If no nondeterminism is desired, assign different priorities to the effects
### Models:
Once the individual components constituting a model have been modeled, they have to be composed together into a ModelBase instance, which can subsequently be analyzed with S#. Models contain a set of root components that constitute the environment of the analyzed system as well as the actual analyzed system itself. Models can be composed together using arbitrary C# code.
-	S# models are classes derived from ModelBase
-	Models often define a set of constant values that parameterize certain aspects of the model's components
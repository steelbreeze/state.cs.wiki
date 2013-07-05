The **Steelbreeze.Behavior** namespace contains all the fundamental classes and base classes for state.cs. 


## Classes

| Class | Description |
|-------|-------------|
|[FinalState](FinalState Class)|A special kind of state signifying that the enclosing region is completed.|
|[Guard](Guard Class)|A set of default guard conditions for use in transitions.|
|[PseudoState](PseudoState Class)|A pseudostate is an abstraction that encompasses different types of transient vertices in the state machine graph.|
|[PseudoStateKind](PseudoStateKind Class)|Defines the specific semantics of a PseudoState.|
|[Region](Region Class)|A region can be the root state machine or a child of a composite state; it contains states and pseudo states.|
|[State](State Class)| States are the fundamental building block of a state machine; they represent a condition or situation during the life of an object. States may also be used as the root of a state machine.|
|[TransactionManager](TransactionManager Class)|Common class to hold transaction factories.|
|[Transition](Transition Class)|A completion transition between vertices.|
|[Transition&lt;TMessage&gt;](Transition&lt;TMessage&gt; Class)|A transition triggered by an event.|
|[Visitor](Visitor Class)|An implementation of the visitor pattern; may be subclasses to create custom visitors.|
|[XMLSerializer](XMLSerializer Class)|Serializes a state machine.|
|[XMLDeserializer](XMLDeserializer Class)|Deserializes a state machine.|

## Interfaces

| Interface | Description |
|-----------|-------------|
|[ITransaction](ITransaction Interface)|The interface required for transactions.|
[![githalytics.com alpha](https://cruel-carlota.pagodabox.com/837a719cc38ffa18e895dc5f8f72768e "githalytics.com")](http://githalytics.com/steelbreeze/state.cs)
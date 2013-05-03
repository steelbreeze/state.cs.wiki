The **Steelbreeze.Behavior** namespace contains all the fundamental classes and base classes for state.cs. 


## Classes

| Class | Description |
|-------|-------------|
|[FinalState](FinalState)|A special kind of state signifying that the enclosing region is completed.|
|[Guard](Guard)|A set of default guard conditions for use in transitions.|
|[PseudoState](PseudoState)|A pseudostate is an abstraction that encompasses different types of transient vertices in the state machine graph.|
|[PseudoStateKind](PseudoStateKind)|Defines the specific semantics of a PseudoState.|
|[Region](Region)|A region can be the root state machine or a child of a composite state; it contains states and pseudo states.|
|[State](State)| States are the fundamental building block of a state machine; they represent a condition or situation during the life of an object. States may also be used as the root of a state machine.|
|[TransactionManager](TransactionManager)|Common class to hold transaction factories.|
|[Transition](Transition)|A completion transition between vertices.|
|[Transition&lt;TMessage&gt; ](Transition_TMessage)|A transition triggered by an event.|
|[Visitor](Visitor)|An implementation of the visitor pattern; may be subclasses to create custom visitors.|
|[XMLSerializer](XMLSerializer)|Serializes a state machine.|
|[XMLDeserializer](XMLDeserializer)|Deserializes a state machine.|

## Interfaces

| Interface | Description |
|-----------|-------------|
|[ITransaction](ITransaction)|The interface required for transactions.|
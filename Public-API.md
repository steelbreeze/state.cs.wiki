The public API for state.cs exists within the `Steelbreeze.Behavior` namespace.

## Steelbreeze.Behavior Namespace
The **Steelbreeze.Behavior## namespace contains all the fundamental classes and base classes for state.cs. 


## Classes

| Class | Description |
|-------|-------------|
|[FinalState](FinalState)|A special kind of state signifying that the enclosing region is completed.|
|[Guard](Guard)|A set of default guard conditions for use in transitions.|
|[PseudoState](PseudoState)|A pseudostate is an abstraction that encompasses different types of transient vertices in the state machine graph.|
|[PseudoStateKind](PseudoStateKind)|Defines the specific semantics of a PseudoState.|
|[Region](Region)|A region can be the root state machine or a child of a composite state; it contains states and pseudo states.|
|[State](State)| States are the fundamental building block of a state machine; they represent a condition or situation during the life of an object.|
|[StateBase](StateBase)|A common base class over State and FinalState.|
|[StateMachineBase](StateMachineBase)|A common base class over Region and Vertex.|
|[TransactionManager](TransactionManager)||
|[Transition](Transition)| |
|[Transition<TMessage>](Transition<TMessage>)| |
|[TransitionBase](TransitionBase)| |
|[TypedTransition](TypedTransition)| |
|[Vertex](Vertex)| |
|[Visitor](Visitor)| |
|[XMLSerializer](XMLSerializer)| |
|[XMLDeserializer](XMLDeserializer)| |

## Interfaces

| Interface | Description |
|-----------|-------------|
|[ITransaction](ITransaction)|The interface required for transactions.|

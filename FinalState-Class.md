A special kind of state signifying that the enclosing region is completed.

## Inheritance Hierarchy
System.Object<br/>
&nbsp;&nbsp;[Steelbreeze.Behavior.StateMachineBase](StateMachineBase Class)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[Steelbreeze.Behavior.Vertex](Vertex Class)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Steelbreeze.Behavior.StateBase](StateBase Class)<br/>
**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Steelbreeze.Behavior.FinalState**

**Namespace**: [Steelbreeze.Behavior](Steelbreeze.Behavior Namespace)

## Syntax
`public sealed class FinalState : StateBase`

## Constructors
|Name|Description|
|----|-----------|
|FinalState(&nbsp;[Region](Region Class),&nbsp;String&nbsp;)|Initialises a new instance of the **FinalState** class.|

## Properties
|Name|Description|
|----|-----------|
|IsActive|Gets a Boolean value that indicates whether the FinalState is currently active (entered, but not exited). (Inherited from [StateBase](StateBase Class))|
|Name|Gets the name of the FinalState. (Inherited from [StateBase](StateBase Class))|
|Parent|Gets the parent [Region](Region Class) of the FinalState. (Inherited from [Vertex](Vertex Class))|

## Methods
|Name|Description|
|----|-----------|
|Accept&lt;TContext&gt;(&nbsp;[Visitor](Visitor Class),&nbsp;TContext&nbsp;)|Accepts a [Visitor](Visitor Class) object (implementation of the Visitor Pattern).|
|Process(&nbsp;Object,&nbsp;[ITransaction](ITransaction Interface)&nbsp;)|Attempts to process a message. Note that as FinalStates do not have outgoing transitions this will return false. (Inherited from [StateBase](StateBase Class))|

## Remarks
When the parent [region](Region Class) reaches a FinalState, it indicates that the region is 'completed' as there can be no outgoing transitions from a FinalState.
[![githalytics.com alpha](https://cruel-carlota.pagodabox.com/837a719cc38ffa18e895dc5f8f72768e "githalytics.com")](http://githalytics.com/steelbreeze/state.cs)
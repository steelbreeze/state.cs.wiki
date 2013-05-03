A special kind of state signifying that the enclosing region is completed.

## Inheritance Hierarchy
System.Object<br/>
&nbsp;&nbsp;[Steelbreeze.Behavior.StateMachineBase](StateMachineBase Class)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[Steelbreeze.Behavior.Vertex](Vertex Class)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Steelbreeze.Behavior.StateBase](StateBase Class)<br/>
**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Steelbreeze.Behavior.FinalState**

## Syntax
`public sealed class FinalState : StateBase`

## Constructors
|Name|Description|
|----|-----------|
|FinalState( Region, String)|Initialises a new instance of the **FinalState** class.|

## Properties
|Name|Description|
|----|-----------|
|IsActive|Gets a Boolean value that indicates whether the FinalState is currently active (entered, but not exited). (Inherited from [StateBase](StateBase Class)|
|Name| |
|Parent| |

## Methods
|Name|Description|
|----|-----------|
|Accept&lt;TContext&gt;| |
|Process| |

## Remarks
When the parent [region](Region Class) reaches a FinalState, it indicates that the region is 'completed' as there can be no outgoing transitions from a FinalState.
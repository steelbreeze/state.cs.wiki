This page summarises the support for UML 2 behavioural state machines in state.cs. 
## Supported UML state machine constructs
* **Region class**
* **State class**, including **Simple**, **Composite**, **Orthogonal** and **Submachine** states.
* **FinalState class**
* **Initial pseudo state**
* **Shallow history pseudo state kind**
* **Deep history pseudo state kind**
* **Entry point pseudo state kind**
* **Exit point pseudo state kind**
* **Junction point pseudo state kind**
* **Choice point pseudo state kind**
* **Exit point pseudo state kind**
* **Transition class**, **High-level**, **Compound**, **Internal**, **Local**, **External** and **Completion** transitions.
* **Vertex class**
* **Run-to-completion**
* **State machine extension**, both Region and State can be subclassed.

## Minor divergences
* **FinalState**: in the UML specification, FinalState inherits from State; in state.cs, both FinalState and State inherit from StateBase. This enables only State to have Entry and Exit actions and outgoing transitions.
* **Region**: in the UML specification, Region contains transitions between vertices; in state.cs, transitions are contained by PseudoState and State. This allows for faster selection of a transition (no need for an initial filter by State or PseudoState).
* **Transition**: In state.cs, there are two implementations of the Transition class, one with a template parameter defining the type of the message expected for event-based transition allowing guards and traversal effects to query the contents of the event, and one without a template parameter for continuation transitions. 

## Unsupported UML state machine constructs
* **StateMachine class**: in state.cs you can use both the Region and State classes as a state machine; a state machine in state.cs is simply a region or state that does not have a parent state or region. As a general rule you should use a region, unless you want orthogonal regions at the top level of your machine in which case use state. Therefore, implementing a StateMachine class as per UML seemed a little redundant and forces the overhead child regions at the top level regardless of a requirement for them.
* **Do activities**: do activities start processing on state entry and either stop when the action is complete or continue until the state is exited. These are not supported as it would require state.cs to implement threads to control the do activity processing which may cause conflict with any other threading model in the user code. As a work-around, users can simulate a do activity by starting a task in a state's on entry activity and cancelling it in the state's exit activity.
* **Fork/Join pseudo state kinds**: the confluence of fork/join and [external transition](External Transitions) semantics leads near impossible to implement logic (ie. an external transition enters a region that's on one path from a fork, but never passes through the fork, it is difficult to know what to do at the join). As a work-around, users can simulate fork/join behaviour through the use of orthogonal regions. While it may be possible to determine the required logic, it will probably violate the [design principles](Design Principles) for state.cs.
* **Terminate pseudo state kind**: only unsupported as I've yet to design a good implementation for it. As a work-around, a transition in the top-level region to a final state will achieve a similar result.
* **TimeEvent**: timed events would require threading and scheduling which may conflict with user threading and scheduling.
* **ConnectionPointReference**: this is required in UML to facilitate entry and exit point pseudo states and sub-machine states; the implementation of state.cs supports these capabilities without the need for ConnectionPointReference.
[![githalytics.com alpha](https://cruel-carlota.pagodabox.com/837a719cc38ffa18e895dc5f8f72768e "githalytics.com")](http://githalytics.com/steelbreeze/state.cs)
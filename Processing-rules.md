The following rules determine the execution performed within state.cs.
## Event execution
When an message is passed into a node (region or state) for processing, the following rules are applied:

1. Regions delegate the event to their currently active child state for processing.

2. A state will look at its outbound transitions an look for a transition where the type of the message matches the template parameter of the transition and the transitions guard evaluates true (or is null). If one is found it it executed (see transition execution below), if not the message is delegated to all child regions for potential execution; if more than one transition is found, the state machine is considered ill-formed and an exception is thrown (see [transaction management](Transaction Management) for behaviour).

## Transition execution
A hierarchical state machine can be viewed as a tree made up of alternating layers regions and states.
![Layers](https://raw.github.com/steelbreeze/state.cs/master/images/statemachineandtree.png)
This diagram shows a controller for a cassette player, and the tree shows the states and regions in tree form. Note that there are default regions not shown on the diagram.

Given this view of state machines, the execution of a transition between source and target vertices always follows these three simple rules:

1. Find the lowest common ancestor node between the source and target vertices in the tree; exit source ancestry from below the common ancestor; perform and transition effects; enter the target ancestry from below the common ancestor.

2. If an attempt is made to enter an already active node, exit it first, then re-enter (this ensures the number of calls to entry and exit actions are always equal).

3. Check for and execute completion transitions.

Note: an internal transition does not have a target vertex defined, so only the transition effect is called.

The common ancestor of a pair of vertices is fixed at initialisation time, therefore the steps in #1 above a known at initialisation time, therefore, these steps are derived while constructing the transition and cached for future use. This is a key contributor to the performance of state.cs.
[![githalytics.com alpha](https://cruel-carlota.pagodabox.com/837a719cc38ffa18e895dc5f8f72768e "githalytics.com")](http://githalytics.com/steelbreeze/state.cs)
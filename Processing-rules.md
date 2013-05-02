The following rules determine the execution performed within state.cs.
## Transition execution
Assuming that a state machine is a tree made up of layers of alternating regions and states, then the execution of a transition between source and target vertices always follows these three simple rules.

1. Find the lowest common ancestor node between the source and target vertices in the tree; exit source ancestry from below the common ancestor; perform and transition effects; enter the target ancestry from below the common ancestor.

2. If an attempt is made to enter an already active node, exit it first, then re-enter (this ensures the number of calls to entry and exit actions are always equal).

3. Check for and execute completion transitions.

Note: an internal transition does not have a target vertex defined, so only the transition effect is called.
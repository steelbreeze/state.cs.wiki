The [compound transition](Compound Transition) that is performed in response to an [event](Events) passed to Region.Initialise, State.Initialise, Region.Process or State.Process participates in a transaction. Each of these methods has an optional parameter for the caller to pass their own transaction object.
Transaction objects in state.cs must adhere to the ITransaction interface.

The default transaction implementation is set by the TransactionManager.Default attribute and provides a deferred update semantic (updates to Region and StateBase are applied after successful completion of the [compound transition](Compound Transition); in the event of an exception in the user code called by State.Entry, State.Exit or Transition.Effect, the updates will not be applied to Region or StateBase).

An alternative built-in null transaction class is available for high performance scenarios where updates are applied in real-time. This is available through TransactionManager.Null and can be used to set the Default behaviour as follows:
`TransactionManager.Default = TransactionManager.Null`

Finally, you can create your own transaction implementations to participate in your own transaction management strategy. These can be set as the default transaction behaviour or be passed in to the Initialise or Process methods as appropriate.
[![githalytics.com alpha](https://cruel-carlota.pagodabox.com/837a719cc38ffa18e895dc5f8f72768e "githalytics.com")](http://githalytics.com/steelbreeze/state.cs)
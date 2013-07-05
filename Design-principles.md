The design principles for state.cs are as follows:

1. Performance: keep the core logic for state.cs as small and simple as possible. This has resulted in a small set of [processing rules](Processing Rules) that are consistently applied.

2. Flexibility: provide a variety of ways to use state.cs without sacrificing performance; from a very simple machine with just one region and a few states, to large hierarchical machines with orthogonal regions.

3. Pay for what you use; while state.cs can handle complex state machines, small simple state machines should not pay the price (in performance terms) for this capability.

4. Assume the user of state.cs knows what they are doing; do not write overly defensive code to protect those that do not.

5. The code should not depend upon anything other than the .NET framework.
[![githalytics.com alpha](https://cruel-carlota.pagodabox.com/837a719cc38ffa18e895dc5f8f72768e "githalytics.com")](http://githalytics.com/steelbreeze/state.cs)
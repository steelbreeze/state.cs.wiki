The approach to unit testing state.cs is very simple. An additional console application should be built from the files under the test directory. In the post-build events for that assembly, enter `call $(TargetPath)`.

As the tests are written with a set of assertions, this will cause the build to break if any of the assertions fail.

As the tests require state.cs, it will get rebuilt if state.cs changes and the tests will therefore run.
[![githalytics.com alpha](https://cruel-carlota.pagodabox.com/837a719cc38ffa18e895dc5f8f72768e "githalytics.com")](http://githalytics.com/steelbreeze/state.cs)
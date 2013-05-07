The approach to unit testing state.cs is very simple. An additional console application should be built from the files under the test directory. In the post-build events for that assembly, enter `call $(TargetPath)`.

As the tests are written with a set of assertions, this will cause the build to break if any of the assertions fail.
Scopes are a very powerful feature of Peridot. All tests and suites in Peridot have a [Scope](http://peridot-php.github.io/docs/class-Peridot.Core.Scope.html) associated with them.

A scope's most basic use is a place to safely store state for a test without causing collisions with tests themselves. When a test or suite makes a reference to `$this` it is actually referring to the `Scope` of that test or suite.

##Extending functionality with scopes
Since `$this` refers to a `Scope` inside of a test or suite, it gives us the ability to add additional state and behavior to that `Scope`.

How can we do this? Peridot uses a concept of *child scopes* to mix specialized behavior into an existing scope. This is exactly how the [HttpKernel plugin](https://github.com/peridot-php/peridot-httpkernel-plugin) adds BrowserKit functionality to tests, and how the [Prophecy plugin](https://github.com/peridot-php/peridot-prophecy-plugin) is able to automatically inject mocks into tests.
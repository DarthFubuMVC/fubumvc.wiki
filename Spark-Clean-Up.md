## View Discovery  

* Start by looking at folders under package containing action call.
  * Shared folders on all descriptors in all packages (convention). Host level folders should get attached last to all descriptors inside packages because these are least specific.

  * Shared folders scoped to individual packages. Implies policy/dsl that scopes a package.  

* Should fallback to host application

* No hard-coding package folders (should pull from packages themselves)

* Packaging debug mode does not have enough information to find views

## Diagnostics  

* Push diagnostics into ISparkPolicy

## View Rendering  

* Implement caching of spark compilation (ISparkViewEntry)

## Ideas

* Multiple views to same output model - useful for mobile clients and similar. Implies strategy to conditionally select view depending on context. 
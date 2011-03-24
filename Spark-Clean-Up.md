## View Discovery  

* Start by looking at folders under package containing action call.
  * Shared folders on all descriptors in all packages. App level folders that get attached last to all descriptors inside packages.

  * Shared folders on all descriptors scoped to a package. Implies policy/dsl that scopes a package.
  

* Should fallback to host application

* No hard-coding package folders (should pull from packages themselves)

* Packaging debug mode does not have enough information to find views

## Diagnostics  
* Push diagnostics into ISparkPolicy

## View Rendering  
* Implement caching of spark compilation
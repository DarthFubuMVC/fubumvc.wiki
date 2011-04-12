# Compliance Guide for IoC Integration with FubuMVC

FubuMVC extensively uses the power of your IoC container, more so that other .Net options.  That integration affords a great deal of power to the framework while making the implementation of FubuMVC simpler than it would be otherwise.  The downside of that IoC usage is that integrating a new type of IoC container is somewhat more complicated than other .Net frameworks.  FubuMVC was originated by the core StructureMap [LINK] team and much of the IoC usage in FubuMVC is admittedly skewed to StructureMap's behavior and characteristics.

FubuMVC was built to be IoC agnostic, so fear not if you don't want to or can't use StructureMap on your project.  If an IoC integration isn't already available for your container of choice, this guide will walk you through creating a new IoC integration with FubuMVC. 


## Assumptions and Requirements for IoC Behavior

**Arbitrary concrete types** -- FubuMVC assumes that an IoC container can resolve arbitrary concrete types upon request, regardless of whether or not that concrete type has been explicitly registered with the IoC container.


### Common Service Locator -- The CSL [LINK] library is used to provide a service locator gateway in some of the internals.  The IoC container must be able to resolve a CSL facade in constructor functions like this:

 


## Services that must be scoped per web request


## Creating an IContainerFacility



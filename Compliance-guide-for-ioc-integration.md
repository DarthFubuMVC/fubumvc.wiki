# Compliance Guide for IoC Integration with FubuMVC

FubuMVC extensively uses the power of your IoC container, more so that other .Net options.  That integration affords a great deal of power to the framework while making the implementation of FubuMVC simpler than it would be otherwise.  The downside of that IoC usage is that integrating a new type of IoC container is somewhat more complicated than other .Net frameworks.  

FubuMVC was built to be IoC agnostic.  If an IoC integration isn't already available for your container of choice, this guide will walk you through creating a new IoC integration with FubuMVC. 


## Assumptions and Requirements for IoC Behavior

FubuMVC was originated by the core StructureMap [LINK] team and much of the IoC usage in FubuMVC is admittedly skewed to StructureMap's behavior.  Before you integrate FubuMVC with a new IoC container, make sure your IoC tool can behave according to these assumptions (some IoC tools require optional addon's or configurations to do these things):

**Arbitrary concrete types** -- FubuMVC assumes that an IoC container can resolve arbitrary concrete types upon request, regardless of whether or not that concrete type has been explicitly registered with the IoC container:

```
    public class ArbitraryConcreteClass
    {
        // I should be able to resolve or "get" this from 
        // the IoC container, with the IService dependency resolved,
        // without having to explicitly register ArbitraryConcreteClass
        public ArbitraryConcreteClass(IService dependency)
        {
        }
    }
```


**Common Service Locator** -- The CSL [LINK] library is used to provide a service locator gateway in some of the internals.  The IoC container must be able to resolve a CSL facade in constructor functions like this:

```
        // IServiceLocator should be injected into the constructor as
        // a dependency
        public DisplayFormatter(IServiceLocator locator, Stringifier stringifier)
        {
            _locator = locator;
            _stringifier = stringifier;
        }
```


 


## Services that must be scoped per web request


## Creating an IContainerFacility



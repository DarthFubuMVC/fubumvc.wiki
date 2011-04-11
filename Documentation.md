# Table of Contents

1. [[Getting FubuMVC]]
2. Getting Started
3. Features
4. Architecture
    1. “One model in, one model out”
    1. Composable Runtime Pipeline
    1. Configuration Model 
    1. Conventions, conventions, conventions!
    1. IoC Integration
    1. How a request is handled in FubuMVC
    1. How a FubuMVC application is bootstrapped
5. Model Binding
    1. Resolving objects from Http request data
    1. Default Capabilities
    1. Extending model binding
6. IoC Integration
    1. Compliance guide for IoC integration
    1. Understanding the ObjectDef model
    1. Registering IoC services
    1. Using StructureMap with FubuMVC
7. Common FubuMVC Services
    1. Passing and tracking state within a request (IFubuRequest)
    1. Converting string values (IObjectConverter)
    1. Accessing the Http request
    1. Writing to the Http response
    1. Resolving types
8. Routes and Url's
    1. Explicitly configuring routes
    1. Conventional routes and route policies
    1. Resolving Url's
    1. _Open_ or _Templated_ Url's
    1. Url forwarding
9. Interacting with Http
10. [[Bootstrapping]] a FubuMVC Application
11. The Configuration Model
    1. The BehaviorGraph
    1. BehaviorNode's 
    1. Authorization
    1. Modeling Routes and Url's
12. Configuration and Registration
    1. Working with conventions and policies
        1. Writing Custom Conventions or Policies
        1. Action discovery
        1. View attachment conventions
        1. Output conventions
        1. Default conventions
        1. Applying wrappers or filters
    1. Explicit registration
13. Security
    1. Authentication
    1. Anti Forgery Tokens
    1. Authorization
        1. Handling Authorization Failures
        1. Endpoint Authorization
            1. Role based
            1. Custom rules and policies
        1. Integration with screen elements and navigation
    1. Field level authorization
14. View Helpers
15. Working with WebForms
16. Working with Spark
17. Ajax Services
    1. Content Negotiation (conneg)
    1. Working with Json endpoints
    1. Working with Xml endpoints
    1. String or Html fragments
18. Script Management
19. Diagnostics
    1. Basic Diagnostics
    1. Advanced Diagnostics
        1. Route Explorer
        1. BehaviorChain Diagnostics
        1. Request Tracing
        1. Package Loading
        1. Authorization Rules
        1. Html Convention Preview
        1. Script Manager Preview
        1. Model Binding Preview
20. Composing Views
    1. Partial Requests
    1. _Headless_ / _Action-less_ Views
    1. Content Extensions
21. Html Conventions (this is big)
22. Extensibility and Modularization
    1. Integration with Bottles
    1. Areas / Slices
    1. Engines
23. Deployment
24. Working with the fubu.exe command line tool
25. FubuValidation (probably gets pulled out)
26. Localization (FubuLocalization)
27. HtmlTags (just a link)
28. Composing the Runtime Execution
    1. Behaviors
    1. Conditional pipeline execution / redirects / transfers
    1. Wrappers


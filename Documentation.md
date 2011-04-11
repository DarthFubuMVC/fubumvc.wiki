h1. Table of Contents


# Getting FubuMVC
## Forking and downloading the code
b.	Building the source
c.	Download official binaries
2.	Getting Started
a.	Automated FubuMVC “Warmup”
b.	Installing on IIS and Windows
c.	Installing on Linux/Mono web servers
d.	Creating a new FubuMVC solution
3.	How does FubuMVC work?
a.	“One model in, one model out”
b.	Composable Runtime Pipeline
c.	Configuration Model 
d.	Conventions
e.	IoC Integration
f.	How a request is handled in FubuMVC
4.	Model Binding
a.	The DefaultModelBinder
i.	Capabilities
ii.	Integration with IoC
iii.	Writing custom property binders
iv.	Overriding conversion policies
v.	Binding collections
b.	Writing custom model binders
5.	IoC Integration
a.	How FubuMVC uses an IoC container
b.	Compliance guide for IoC integration
c.	Using StructureMap
6.	Low level services
a.	IFubuRequest
b.	IObjectConverter
c.	ISmartRequest
d.	IOutputWriter
e.	IStreamingData
7.	Routes and Urls
a.	Explicitly configuring Routes
b.	Conventionally configure Routes
c.	Route policies
d.	Resolving Url’s with IUrlRegistry
i.	Url forwarding
ii.	Url categories
iii.	“Open” or templated url’s
8.	Configuration Model
a.	Working with the BehaviorGraph (Guide)
i.	Composing Behaviors 
b.	IoC configuration with ObjectDef
c.	The RouteDefinition model
d.	Authorization rules
9.	Interacting with Http
a.	All the http abstractions
10.	Configuration
a.	The FubuRegistry
b.	Service Registry
c.	FubuRegistryExtensions
d.	Explicit DSL registration
e.	Conventions
i.	Actions and Assemblies
ii.	Routing conventions
iii.	View attachment conventions
iv.	Output policies
f.	
11.	Security
a.	Anti forgery tokens
b.	Endpoint authorization
i.	Handling authorization failures
ii.	Role based authorization
iii.	IAuthorizationPolicy
iv.	IAuthorizationRule
c.	Integrating authorization rules with navigation and screen elements (guide)
i.	EndpointService
ii.	AuthorizationPreviewService
d.	Field level authorization / Degrading field access
12.	Working with WebForms
13.	Working with Spark
14.	Building Ajax Endpoints
a.	Content Negotiation (Conneg)
i.	ConnegNode
ii.	MediaProcessors
iii.	Formatters
b.	Working with Json
i.	Json Writer
ii.	Json Reader
c.	Html fragments
d.	String fragments
e.	Xml endpoints
15.	Script Manager
16.	Diagnostics
a.	Basic Diagnostics
b.	Advanced Diagnostics
i.	Route Explorer
ii.	Request Explorer
iii.	Authorization Explorer
iv.	Packaging / Bootstrapping Report
c.	Request Tracing
d.	Adding your own diagnostics
17.	Composing Views
a.	Partial Requests
b.	“Action-less” or “Headless” Views
c.	Content Extensions
18.	Html Conventions
a.	InputFor
b.	DisplayFor
c.	LabelFor
19.	Default Conventions
20.	Extensibility and Modularization
a.	Integration with “Bottles”
i.	Creating and working with Areas / Slices
1.	FubuExtensionRegistry
ii.	Building “Engines”
iii.	Developing with Packages
iv.	Importing views
v.	Importing content
vi.	Importing scripts
vii.	Importing styles
viii.	IoC integration
ix.	Data / Installers / Activators
b.	FubuRegistryExtensions
i.	Importing conventions
c.	Content extensions
21.	Deployment
22.	Working with the fubu.exe command line tool
23.	FubuValidation
24.	Localization integration
25.	HtmlTags
26.	Composing Behaviors
a.	Flow control with FubuContinuation / Redirectable
b.	Wrappers (Filters)
c.	Conditionally apply Wrappers

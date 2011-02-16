# Roadmap

## Fubu 1.0 Release
1.	New solution / new project / new package project “warmup” commands
2.	Self-deploying fubu story (being done as part of Dovetail project)
3.	Spark cleanup
4.	Dovetail team to convert “blue” codebase to FubuValidation
5.	Move Dovetail  “crud” infrastructure to FubuFastPack
6.	Clean up BehaviorGraph / ObjectDef based on feedback from the FubuFastPack work
7.	FubuMVC.Validation package.  Reusable validation integration “recipes.”  Html conventions, BehaviorGraph conventions, pipeline integration.  Should be possible to swap other validation engines in later
8.	Model binding work over.  Remove all service location.  Enable runtime selection of binders.  Eliminate the Lambda model inside value converters.  Driven by feedback from writing custom binders and converters in FubuFastPack
9.	Split up the GitHub repository. 
    a. HtmlTags
    b. FubuCore & FubuLocalization
    c. FubuFastPack
    d. FubuMVC:  FubuMVC.Core, spark integration, StructureMap integration
    e. FubuValidation and FubuMVC.Validation package
f.	“Bottles”
10.	Release HtmlTags 1.0
11.	Release FubuCore 1.0
12.	Release Bottles 1.0
13.	Windsor integration – precursor is Jeremy writing up a guide and/or automation tests for container compliance.
14.	Remove service location from html conventions
15.	Cleanup  API between InvokePartial and Partial().  InvokePartial code sucks.
16.	Remove Webforms support to a new project
17.	Content negotiation support in ObjectResolver.  Choose serialization or model binding dependent upon mimetype of request, default to model binding
a.	Default policy for output that uses mimetype to decide how to output a model
18.	Documentation!!!
19.	Add Xml comments to all public API’s
20.	Guides
a.	Model binding
b.	Url / Route conventions
c.	Url resolution
d.	Html conventions
e.	Action discovery
f.	Working with BehaviorGraph
g.	“Filters”
h.	Building custom Behaviors
i.	Bootstrapping and application
j.	Authorization
k.	Navigation
l.	IoC integration
m.	Building and using packages
n.	Localization
o.	Validation integration
p.	Html helpers
21.	Flesh out default conventions for routes, html conventions, action selection
22.	Script Manager improvements
a.	“PageScript”
b.	Localization script.  I.e., use scriptname.en-us.js or scriptname.en-gb.js
c.	Move url from _scripts/_images to _content/scripts, blah, blah, blah
23.	Mono CI build.
24.	StoryTeller test coverage for all *major* features.  StoryTeller CI build.  Possibly switch to WebDriver / Selenium 2 to get browser matrix.  **Maybe** start FubuMVC.StoryTeller for reusable test infrastructure.
25.	Improve test coverage
26.	Sample application(s).  FubuMusicStore?  FubuNerdDinner just doesn’t work very well



##Medium Term
1.	Redo the Url/Route conventions (???)
2.	Integrate fubu “Bottles” support with either Nuget or OpenWrap
a.	Package dependencies
b.	Package ordering
3.	Razor view engine integration
4.	AutoFac integration
5.	Run FubuMVC via Mono XSP from a console app or embedded DLL.  “Fubu in a box”
6.	XSS and anti-forgery token (already in progress though)
7.	Improved Diagnostics Package
a.	New package using Spark, jquery, CSS to make the UI easier to use
b.	Write more contextual info to the FubuDebug page
c.	Better diagnostics for Ajax endpoints and POST’s
8.	Advanced ScriptManager
a.	CoffeeScript integration
b.	LESS integration
c.	CSS/Script compression recipes
d.	Cdn.google.com (and analogues) integration



##Long Term
1.	Html conventions everywhere
2.	OWIN or OpenHttp support.  
3.	Eliminate **all** coupling to ASP.Net / IIS.  Make IIS run in an adapter model to OWIN / OpenHttp.
4.	NDjango view engine?
5.	Other IoC containers?
6.	NHaml support?


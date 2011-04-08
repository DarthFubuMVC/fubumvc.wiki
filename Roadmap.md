# Roadmap

## Fubu 1.0 Release
1.	New solution / new project / new package project “warmup” commands **In Progress (Sam Merrell)**
2.	Self-deploying fubu story (being done as part of Dovetail project) ** In Progress **
3.	Spark cleanup ** In progress (Josh Arnold, Alex, Jaime) **
4.	Dovetail team to convert “blue” codebase to FubuValidation ** Done **
5.	Move Dovetail  “crud” infrastructure to FubuFastPack ** Done **
6.	Clean up BehaviorGraph / ObjectDef based on feedback from the FubuFastPack work ** In progress (Jeremy) **
7.	FubuMVC.Validation package.  Reusable validation integration “recipes.”  Html conventions, BehaviorGraph conventions, pipeline integration.  Should be possible to swap other validation engines in later
8.	Model binding work over.  Remove all service location.  Enable runtime selection of binders.  Eliminate the Lambda model inside value converters.  Driven by feedback from writing custom binders and converters in FubuFastPack ** Done, pending feedback.  **
9.	Split up the GitHub repository. 
    1. HtmlTags **DONE**
    2. FubuCore & FubuLocalization
    3. FubuFastPack
    4. FubuMVC:  FubuMVC.Core, spark integration, StructureMap integration
    5. FubuValidation and FubuMVC.Validation package
    6.	“Bottles” ** Pulled out in a branch **
10.	Release HtmlTags 1.0 ** In progress (Josh Flanagan) **
11.	Release FubuCore 1.0
12.	Release Bottles 1.0
13.	Windsor integration – precursor is Jeremy writing up a guide and/or automation tests for container compliance. ** Delayed **
15.	Cleanup  API between InvokePartial and Partial().  InvokePartial code sucks.
16.	Remove Webforms support to a new project
17.	Content negotiation support in ObjectResolver.  Choose serialization or model binding dependent upon mimetype of request, default to model binding

    1.   Default policy for output that uses mimetype to decide how to output a model
18.	Documentation!!!
19.	Add Xml comments to all public API’s ** In progress **
20.	Guides

    1.	Model binding
    1.	Url / Route conventions
    1.	Url resolution
    1.	Html conventions
    1.	Action discovery
    1.	Working with BehaviorGraph
    1.	“Filters”
    1.	Building custom Behaviors
    1.	Bootstrapping and application
    1.	Authorization
    1.	Navigation
    1.	IoC integration
    1.	Building and using packages
    1.	Localization
    1.	Validation integration
    1.	Html helpers
21.	Flesh out default conventions for routes, html conventions, action selection. FubuRegistry on a new project should be as empty as possible
22.	Script Manager improvements

    1.	“PageScript”
    1.	Localization script.  I.e., use scriptname.en-us.js or scriptname.en-gb.js
    1.	Move url from _scripts/_images to _content/scripts, **Done**
23.	Mono CI build. **In progress (Alex / Dale)**
24.	StoryTeller test coverage for all *major* features.  StoryTeller CI build.  Possibly switch to WebDriver / Selenium 2 to get browser matrix.  **Maybe** start FubuMVC.StoryTeller for reusable test infrastructure.
25.	Improve test coverage
26.	Sample application(s).  FubuMusicStore?  FubuNerdDinner just doesn’t work very well
27. Revisit the "FubuContinuation / Redirectable" model.  Maybe an "InterceptedActionCall"?


##Medium Term
1.	Redo the Url/Route conventions (???)
2.	Integrate fubu “Bottles” support with either Nuget or OpenWrap

    1.	Package dependencies
    1.	Package ordering
3.	Razor view engine integration
4.	AutoFac integration
5.	Run FubuMVC via Mono XSP from a console app or embedded DLL.  “Fubu in a box”  ** In progress (Alex) **
6.	XSS and anti-forgery token ** Done **
7.	Improved Diagnostics Package ** In progress (Josh Arnold) **

    1.	New package using Spark, jquery, CSS to make the UI easier to use
    1.	Write more contextual info to the FubuDebug page
    1.	Better diagnostics for Ajax endpoints and POST’s
8.	Advanced ScriptManager

    1.	CoffeeScript integration
    1.	LESS integration
    1.	CSS/Script compression recipes
    1.	Cdn.google.com (and analogues) integration



##Long Term
1.	Html conventions everywhere
2.	OWIN or OpenHttp support.  
3.	Eliminate **all** coupling to ASP.Net / IIS.  Make IIS run in an adapter model to OWIN / OpenHttp.
4.	NDjango view engine?
5.	Other IoC containers?
6.	NHaml support?


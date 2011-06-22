# Roadmap

## Fubu 1.0 Release

Right now, the thinking is that we'll make a public beta release at the end of April 2011 and the official 1.0 release around July 1, 2011.

### In progress

1. Spark cleanup **Alex, Jaime**
1. Release HtmlTags 1.0 **In progress (Josh Flanagan)**
1. Mono CI build. **Alex / Dale**
1. Improved Diagnostics Package **Josh Arnold** -- Pending ActionLess View rework
1. Add Xml comments to all public API’s **Jeremy**
1. Review all FubuRegistry public API's **Jeremy**

### TODO
1. Improve the diagnostics for model binding to include PropertyEditor / ConversionFamily / ModelBinder selection **This is here because I think it's necessary to lock down the model binding API**
11. Release FubuCore 1.0
12. Release Bottles 1.0
1. Nuget-ify and release FubuSpark
1. ActionLess Views
20.	Guides
    1.	Model binding
    1.	Working with Routes and Url's
    1.  HtmlTags (?)
    1.	Html conventions
    1.  Ajax Endpoints and Conneg
    1.	Action discovery
    1.	Working with BehaviorGraph
    1.	“Filters”
    1.	Building custom Behaviors
    1.	Bootstrapping an application
    1.	Authorization
    1.	Navigation
    1.	IoC integration
    1.	Building and using packages
    1.	Localization
    1.	Validation integration
    1.	Html helpers
28. Eliminate all the TODO's in the codebase 





### Completed
* Dovetail team to convert “blue” codebase to FubuValidation
* Move Dovetail  “crud” infrastructure to FubuFastPack
* Clean up BehaviorGraph / ObjectDef based on feedback from the FubuFastPack work
* Model binding work over.  Remove all service location.  Enable runtime selection of binders.  Eliminate the Lambda model inside value converters.  Driven by feedback from writing custom binders and converters in FubuFastPack
* Move script manager url from _scripts/_images to _content/scripts
* XSS and anti-forgery token
* Moved HtmlTags to a separate repository
* **Simple** Content negotiation support in ObjectResolver.  Choose serialization or model binding dependent upon mimetype of request, default to model binding.  Not trying to play a fullblown "FubuRest" card ** Jeremy **
* Pull Packaging into the new "Bottles" project and repository
* Remove Webforms support to a new project
* Type scanning for service registrations.  Basically putting StructureMap's AssemblyScanner over FubuRegistry for IoC neutral way of registering services
* Split the repository
    2. FubuCore & FubuLocalization
    3. FubuFastPack
    4. FubuMVC:  FubuMVC.Core, spark integration, StructureMap integration
    5. FubuValidation and FubuMVC.Validation package
* Deal with any ignored tests.  Eliminate them if they don't add any value
* Sample application(s).  FubuMusicStore?  FubuNerdDinner just doesn’t work very well
* Run FubuMVC via Mono XSP from a console app or embedded DLL.  “Fubu in a box”  ** Alex **

### Deferred 
* FubuMVC.Validation package.  Reusable validation integration “recipes.”  Html conventions, BehaviorGraph conventions, pipeline integration.  Should be possible to swap other validation engines in later
* IoC integration guidelines and acceptance tests
* Windsor integration
* New solution / new project / new package project “warmup” commands **Sam Merrell / Jason Staten**
* Fubu "Continuous Delivery" recipes based on "Bottles" (the packaging) **Team Dovetail (in progress, but not trying to do this for 1.0)**
* Razor support -- pending the Spark cleanup work so we can reuse the pattern
* StoryTeller test coverage for all *major* features.  StoryTeller CI build.  Possibly switch to WebDriver / Selenium 2 to get browser matrix.  **Maybe** start FubuMVC.StoryTeller for reusable test infrastructure.  **Not going to happen until StoryTeller is easier to work with -- Jeremy**
* Flesh out default conventions for routes, html conventions, action selection. FubuRegistry on a new project should be as empty as possible
* Script Manager improvements
    1.	“PageScript” -- automatically push PageScript("name.js") to the bottom of the dep. graph
    1.	Localization script.  I.e., use scriptname.en-us.js or scriptname.en-gb.js
    1.  option to validate the script graph (make sure files it refers to exist)
* Revisit the "FubuContinuation / Redirectable" model.  Maybe an "InterceptedActionCall"?
* Review of all the Http abstractions
* Add StoryTeller tests to the CI build. 
* Rename the InvokePartial API to eliminate confusion with Partial().  InvokePartial code sucks, but it serves its purpose.

##Medium Term
1.	Redo the Url/Route conventions (???)
2.	Integrate fubu “Bottles” support with either Nuget or OpenWrap
    1.	Package dependencies
    1.	Package ordering
3.	Razor view engine integration
4.	AutoFac integration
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


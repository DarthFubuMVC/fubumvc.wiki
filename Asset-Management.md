# Asset Management

## Existing Functionality
* Script Dependency Management DSL
    * CRUD includes jquery.forms.js, jquery.validation.js, blah (Named Script Sets)
    * DSL (*.script.config) files
    * A requires B (dependencies)
    * A1 extends A (extensions)
    * jquery is jquery.1.4.js (aliasing, helps with versioning)
    * ordered set CRUD is (ordered named sets)
* this.Script() -- add a new script dependency in the view itself to the graph (or in a script activator).  Does NOT write script tags out.  Can be a set name, a script name, or an alias  
* ScriptRequirements -- class scoped to a request that allows code to add a new script dependency.  this.Script() extension method delegates to ScriptRequirements.  Html helpers or view activators or even other behaviors can use ScriptRequirements to add scripts to a view
* this.CSS() -- adds a *single* CSS <link /> tag to a page.
* this.WriteScriptTags() -- writes out all the script tags out, using the declarations and script dependencies to both find and order the tags on a page

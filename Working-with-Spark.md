# Working with Spark

The Spark support in FubuMVC is

 - Conventional.
 - Allows for configuration
 - Pluggability

 - Note: We do not support all spark features that are mentioned in the [spark documentation](http://sparkviewengine.com/documentation) - We have aimed to support what we find most useful in a FubuMVC environment. If you find some parts lacking please contact us on the [mailing list](https://groups.google.com/d/forum/fubumvc-devel).

 - Package support.

##How to use it

There are two ways to enable Spark for your web application. You can either choose to use Spark directly by adding a project reference to the FubuMVC.Spark and specify the following in your ```FubuRegistry``` class:

```this.UseSpark();```

The second approach to enable Spark support is to install the Spark package into your web application - this approach does not require any explicit reference to the FubuMVC.Spark project nor changes to your ```FubuRegistry. [TODO: clarify steps to create and/or use a package]

## Views

Views are attached by their view model type (output type on action call). This means that you _need_ to specify the full type name of viewmodel in your ".spark" template, e.g. ```<use viewmodel="full.type.name"/>```, and it is picked up if some action call has that output type.

Support for built-in view attachment conventions in FubuMVC (```IViewsForActionFilter```):

  -  ```by_ViewModel_and_Namespace_and_MethodName()```
  -  ```by_ViewModel_and_Namespace()```
  -  ```by_ViewModel()```

This implies that you are free to organize your views by placing them in the same folder as their corresponding controller or in a folder that contains all your views, for instance.

[Mention diagnostics: what we log during bootstrapping]

## Master pages

  - Master page search algorithm:...

  Master page declaration in your view:

  - Implicit master page : Assumes "Application.spark".
  - Explicit master page : ```<use master="Admininistration"/>```
  - Suppressing master page : ```<use master=""/>``` entails that no master page is used.

  - Packages

## Bindings
  
   - Bindings search algorithm:...
   - Packages
   - Overrulings

## Render strategies:

 - Normal rendering - master page, if any, is used.
 - Nested rendering (invoked via Partial) - master less version is used.
 - Ajax request rendering - master less version is used.
 - Custom strategy... 

## Configuration

- Parts that you can configure. [master name, bindings name, shared folder names] 
- DSL

##Caveats

 - [Describe assembly name + view folder approach for namespace and its limitations]

 - If you have two output types with the same full name then we do not attempt to create a viewtoken of it. This is reported in the log.
 
 - Implicit master page is "Application.spark" - We will allow for DSL overruling on this.
 
 - Currently we just look for bindings called "bindings.xml" - We will allow for DSL overruling.  
 
 - You need to specify full type name. We do not (currently) account for <use namespace=""/>.

##Not supported

 - Any other language, e.g. JS, than C# for spark views.
 - Including files with ```<include href="">``` in .spark views.
 - Dynamic viewdata in the form of ```<use viewdata x="System.string"/>```.
# A couple of Q&A fetched from Google Groups and SA

## Q
I just get an error in chrome like the following:
This XML file does not appear to have any style information associated with it. The document tree is shown below.
## A
what your are seeing is the XML representation of your model because a view couldn't be located. That's part of the built-in content negotiation. If the model had any properties on it, you would see that data serialized as XML.
[Source](https://groups.google.com/forum/#!topic/fubumvc-devel/no_leWt-PYY)

## Q
What's the preferred way to order/reorder behaviors?
## A
The "preferred" way is to use the Policies.Reorder method. Here's an example:

registry.Policies.Reorder(x =>
		    {
			    x.WhatMustBeBefore = node => node is MyNode;
			    x.WhatMustBeAfter = node => node is OutputNode;
		    });


WhatMustBeBefore and WhatMustBeAfter are just Func<BehaviorNode, bool> for a simple match. You can do whatever you want there.
[Source](https://groups.google.com/forum/#!topic/fubumvc-devel/w3WHhyUjDRY)

## Q
I made a typo in my Model declaration in a Spark view, and after correcting it, the application is still accessing the previously compiled version in my Temp ASP.NET Files directory. I've cleaned the directory out, recreated the file from scratch, but it's still trying to use the old model declaration.
## A
Did you cycle IIS/IIS Express (or at least "touch" the web.config)? I believe that the model declaration is used during initial bootstrapping in wiring up which views go to which routes
[Source](https://groups.google.com/forum/#!topic/fubumvc-devel/UkVGZMWHOTE)

## Q
I'm trying to implement themes support, but as far as I see I won't be able too. The problem: the ViewAttacher simply ignores the cases when more than one view for one action is found.   
## A
Runtime attaching, no, but you *can* attach multiple views to the same endpoint with a condition that is evaluated at runtime to select the view (or really just a media writer). (a code sample would be cool)

## Q
Is there a way to invoke a partial without a model? Or can a partial take a dynamic or an IEnumerable<> as a model? It seems awkward to define an empty class just to have a typed partial view.
## A
As for dynamic, that's just really not idiomatic Fubu.  To get any real advantage out of fubu on the view side you'd wanna be heavily utilizing html conventions and that means strong typed views.  Couldn't you just use Razor's own partial (forgive me, but I use Spark and don't know if Razor supports that) support to render a view w/o invoking a fubu partial at all? 
[Source](https://groups.google.com/forum/#!topic/fubumvc-devel/ZMpxTVMXwL4)

## Q
 when a user registers/creates a new account, I want to log them in automatically.
## A
In your registration endpoint, you could take a dependency on IAuthenticationSession and use the MarkAuthenticated method. That will propagate throughout the authentication infrastructure (potentially sending down the appropriate cookies as well).
[Source](https://groups.google.com/forum/#!topic/fubumvc-devel/YbLKL-ROi8g)

## Q
If a client sends me badly-formed json, the formatter throws an exception which is unhandled, so the service returns an HTTP 500 (Internal Server Error) error.  I would feel much better about returning an HTTP 400 error, since the problem was with the request and not with my handling of their request.
## A
Your behavior that does the error catching/400 needs to be *before* the InputNode in the chain.
[Source](https://groups.google.com/forum/#!topic/fubumvc-devel/NtWPgIKR4Bs)

## Q
Does FubuMVC work on .NET 3.5?
## A
Sorry no, it works on 4.0 and 4.5 only.

## Q
if a user hits a url and he hasn't been authenticated yet, he's being redirected to the login screen. But after he successfully authenticated, I want to redirect him to the page he intended to visit originally. 
## A
We have on our login model a property of type string named ReturnUrl.  Fubu will wire this up when the login is loaded as long as there is a ReturnUrl in the querystring.  From there, on successful login we check if ReturnUrl is empty, if it is we redirect them to the home page, otherwise we redirect them to the ReturnUrl.

public FubuContinuation Execute(SignInModel model)
        {
            var loggedin = _authenticationService.SignIn(model.UserName, model.Password, true);

            if (loggedin)
            {
                return FubuContinuation.RedirectTo(model.ReturnUrl.IsEmpty() ? _urlRegistry.UrlFor<SomeHomeRequest>() : model.ReturnUrl);
            }

            return FubuContinuation.TransferTo(new SignInRequest { ReturnUrl = model.ReturnUrl, LoginFailed = true });
        }
[Source](https://groups.google.com/forum/?fromgroups=#!msg/fubumvc-devel/9UFiVZaPI3o/BgTFbmu51QkJ)

## Q
How do I add a new method a la DisplayFor?
## A
namespace MyNamespace
{
    public static class FubuPageExtensions
    {
        public static HtmlTag LinkTo(this IFubuPage page, string input)
        {
            return new LinkTag(input, "domain.tld?var={0}".ToFormat(input));
        }
    }
}
...and in my spark view

<use namespace="MyNamespace" />

${this.LinkTo(Model.Something)}
[Source](http://stackoverflow.com/questions/10412333/fubumvc-how-do-i-add-a-new-method-a-la-displayfor)

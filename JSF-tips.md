## Difference between h:button and h:commandButton
https://stackoverflow.com/a/13072025
### <h:button>
The [<h:button>]((http://docs.oracle.com/javaee/6/javaserverfaces/2.1/docs/vdldocs/facelets/h/button.html)) generates a HTML `<input type="button">`. The generated element uses JavaScript to navigate to the page given by the attribute outcome, using a HTTP GET request. 

`<h:button value="GET button" outcome="otherpage" />`  
will generate  
`<input type="button" onclick="window.location.href='/contextpath/otherpage.xhtml'; return false;" value="GET button" />`

Even though this ends up in a (bookmarkable) URL change in the browser address bar, this is not SEO-friendly. Searchbots won't follow the URL in the onclick. You'd better use a `<h:outputLink>` or `<h:link>` if SEO is important on the given URL. You could if necessary throw in some CSS on the generated HTML `<a>` element to make it to look like a button.
### <h:commandButton>
The `<h:commandButton>` generates a HTML `<input type="submit">` button which submits by default the parent `<h:form>` using HTTP POST method and invokes the actions attached to `action`, `actionListener `and/or `<f:ajax listener>`, if any. The `<h:form>` is required.

`<h:form id="form">`  
    `<h:commandButton id="button" value="POST button" action="otherpage" />`  
`</h:form>`  
will generate  
`<form id="form" name="form" method="post" action="/contextpath/currentpage.xhtml" enctype="application/x-www-form-urlencoded">`  
`<input type="hidden" name="form" value="form" />`  
`<input type="submit" name="form:button" value="POST button" />`  
`<input type="hidden" name="javax.faces.ViewState" id="javax.faces.ViewState" value="...." autocomplete="off" />`  
`</form>`

Note that it thus submits to the current page (the form action URL will show up in the browser address bar). It will afterwards forward to the target page, without any change in the URL in the browser address bar. You could add `?faces-redirect=true` parameter to the outcome value to trigger a redirect after POST (as per the [Post-Redirect-Get pattern](http://en.wikipedia.org/wiki/Post/Redirect/Get)) so that the target URL becomes bookmarkable.

## Bean scopes
How to choose the right bean scope: 
https://stackoverflow.com/a/7031941  
Model Managed-Bean Distinctions between different kinds of JSF managed beans: 
https://stackoverflow.com/a/1030196
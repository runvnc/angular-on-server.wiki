We need to pre-render pages on the server for Google to index.  We don't want to have to repeat ourselves on the back end.  I found a few examples of server-side rendering that with Backbone applications, but none showing how to do it with AngularJS.

##First problem: jsdom has no XMLHttpRequest

After I eventually got a very basic AngularJS example running on the server, I moved on to routing.  The first problem I ran into was that jsdom just stubs out the Window objects XMLHttpRequest, so it doesn't do anything.
Solution was pretty simple -- modify a line in lib/jsdom/browser/index.js:

```javascript
...
XMLHttpRequest: require('../../../../xmlhttprequest').XMLHttpRequest,
...
```

##Helping XMLHttpRequest find stuff

Turns out that as the requests were being made from the Angular app on the server, XMLHttpRequest was able to guess that we were pulling from localhost, but didn't know what port to use.  So I just modified the start of the open method in lib/XmlHttpRequest.js:

``` javascript
this.open = function(method, url, async, user, password) {
    url = 'http://localhost:3002/' + url;
```

##Passing paths from Express into the Angular router

When I visit a page on the site, such as /Catalog, I need to render that using Angular JS.  So I added a method to my controller (in public/js/script.js) that I can call from global scope:

```javascript
  $scope.setLocation = function(url) {
    $scope.$location.path(url);
  }
```

The, in the Node server code, I use Angular's $apply to run within the main controller's scope:

```coffeescript
app.get "*", (req, res, next) ->
  e = window.document.getElementById 'mainctl'
  if window.angular?
    scope = window.angular.element(e).scope()
    scope.$apply ->
      scope.setLocation req.url
      return undefined
    delay 50, ->
      res.end window.document.innerHTML
```

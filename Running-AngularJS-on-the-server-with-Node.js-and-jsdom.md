We need to pre-render pages on the server for Google to index.  We don't want to have to repeat ourselves on the back end.  I found a few examples of server-side rendering that with Backbone applications, but none showing how to do it with AngularJS.

##First problem: jsdom has no XMLHttpRequest

After I eventually got a very basic AngularJS example running on the server, I moved on to routing.  The first problem I ran into was that jsdom just stubs out the Window objects XMLHttpRequest, so it doesn't do anything.
Solution was pretty simple -- modify a line in lib/jsdom/browser/index.js:

```javascript
...
XMLHttpRequest: require('../../../../xmlhttprequest').XMLHttpRequest,
...
```
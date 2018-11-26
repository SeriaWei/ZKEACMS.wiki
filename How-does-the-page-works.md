The front end pages are created by user. There is no real physical file in the application. But how do these pages work?
## Route
Routing plays a vital role in the solution. There a lot of routes in the solution, admin route, front end page route etc. The priority of front end page route is the lowest, and it is a “All Catch” route. It means that, all of the request that have not been handled by other routes, will be handled by front end page route. The request will goes into main action in PageController.

![image](https://user-images.githubusercontent.com/6006218/49013799-e26ef880-f1b8-11e8-99c3-8e92d85c21d4.png)

## WidgetAttribute
`WidgetAttribute` is use to get the page layout(HTML, Bootstrap grid), widgets, contents.

![image](https://user-images.githubusercontent.com/6006218/49013843-06323e80-f1b9-11e8-81ae-473a4763d29f.png)

And the attribute decide which layout to use.

![image](https://user-images.githubusercontent.com/6006218/49013859-18ac7800-f1b9-11e8-94d2-8dcaeb5fe7ea.png)

There are two more attribute for different scenarios.
- `EditWidgetAttribute` Be used when design page.
- `ViewPageAttribute`  Be use when view the history page.

## Layout
Front page layout: `/ZKEACMS.WebHost/Views/Shared/_Layout.cshtml`
## Processing flow
Request start `/index` -> Page exists? No -> 404 : Yes -> Get page layout, widgets, contents etc. -> Render widget contents with layout -> Request end.

#Introduction
This documentation will be a high level overview of how to create a new page. I wont go into depth on why or how it works, just how to actually do it.

How single page applications work: http://youtu.be/qvHecQOiu8g

Watch the first part of this video to learn how a SPA uses the hash to change page content.



#Index.html
This is the main page that will be loaded on start. The scripts are placed at the top of the file because the need to be loaded in order for the page to render correctly. The `ng-` tags are part of AngularJS. Think of them as `data-ng-*` without the `data-` prefix. Refer to the comments within the index.html file for an explanation of what each div tag is doing.

In a nutshell, the html on that page will be shown on every page in the app. The pages that you write will be inserted inside of the `ng-view` div.

#Creating a New HTML page
Creating a new HTML page is very straightforward. 

1. Navigate to the **views** folder
2. Create a new HTML file
3. Begin writing your HTML

You do not need to include the DOCTYPE tag, or the HTML, HEAD, and BODY tags. These will come from the index.html file. All that needs to go on this page is the markup for the page you are making.

#Creating a New Controller

Don't worry about this right now I'll write it later.

#Creating the Route to Your Page
The next thing that you need to do is set up a route for your page. 

1. Navigate to the `app.js` file inside of the **js** folder. 
2. Use the template to create any new routes you need.

#Creating a Link to Your Page
Links are still done using anchor tags, however you no longer specify an html file. Instead you use the hash that you used when adding your route. You can use the two links in the header as an example. Notice how the text inside the `href` property is the same as whats in the route definition. 

**NOTE:** All links are prefixed with **#**. You do not have to add the **#** when you define your route.
EJS is a templating engine that can template stuff on the markup through manipulating the back end.

we can template something using partials by creating a "partial" markup on an .ejs file.

For example. if we want to create a head (html <head> ) we just write whatever is usually in the head tag (meta deta and links to css etc) and then with EJS templating we can use the:

<%- include('path/file'); -%> to "paste" it into whichever place we want to render the head. Basically avoiding creating new html pages for each path.


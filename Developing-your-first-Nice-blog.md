First of all, you must install the latest version of Nice using haxelib by running `haxelib install Nice`. This will install the latest Nice binary on your system, allowing you to use it through the command line.

Now, let's get to creating our blog!

Let's create a new folder that will hold our website:

```
mkdir MyNiceSite
cd MyNiceSite
```

Now that we're in the MyNiceSite directory, we can generate a basic project by using the Nice project generator:

`haxelib run Nice create`

If everything goes well, then MyNiceSite will be populated with some files! Now, we can start beefing up our website.
First, let's create a basic layout that every post / page will follow. We can do this by creating a new file in `_layouts` called `index.html`. For the purpose of this article, we will be using the most basic template possible.

```
<html>
        <body>
            <h1>Test</h1>
            {{{body}}}
        </body>
</html>
```

Let's finish this website up by adding a post! We can do this by creating a file in `_posts` called `test.html`. In test.html, paste this basic post:

```
---
title: Test
---

Hello, this is a test post.
```

All we are doing is creating a post that is called 'Test' and has a body of 'Hello, this is a test post.' Currently, our website has a base theme and a post. However, we need to define a landing page that is shown when our website is loaded. We will do this by creating a new *page* in `_pages` called `index.html`.

```
---
title: Home
---

<p>Welcome to my landing page!</p>
```
Awesome! Now all we have to do is generate our project.

To build our project, run this command:
`haxelib run Nice build`

This command will compile your website in the `_public` folder. To run it, all you have to do is start a local web server in the `_public` directory. If you open it up, you should see the landing page. By navigating to `_posts/test.html`, you see our post! Now, this site isn't very clean or easy to use. This is where theming comes in! Nice exposes an array of every post and page's data so that you can create navigation systems in your themes. For instance, if you wanted to create a list of links to your posts, you would insert this into your theme:

```
<ul>
{{#posts}}
    <li><a href="/_posts/{{name}}">{{title}}</a></li>
{{/posts}}
</ul>
```

That is basically it for creating Nice projects!
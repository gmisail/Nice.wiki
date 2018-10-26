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

All we are doing is creating a post that is called 'Test' and has a body of 'Hello, this is a test post.' Time to generate our project!

To build our project, run this command:
`haxelib run Nice build`


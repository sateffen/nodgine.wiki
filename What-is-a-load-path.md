So, here I want to tell you, what's the meaning of load-path. But first of all, I want to tell, why it exists.

While working with NodeJS applications, I realized, that my strongest opponent were paths. Relative and absolute paths were not cool to organize a huge project. So I thought about what to do to solve this problem.

In PHP you've got an autoloader together with an includepath. In javascript I didn't find a way to resolve object-identifiers while creating new objects, so an autoloader is not possible that simple, but something like an includepath is possible. So I created a function, that adds a possibility to add a path, and this function will search for every javascript file in it, so you get something like an includepath. Then you can load this files by a specific name.

This name should not be a path, cause I wanted to get away from the paths. For PHP you've got the [PHP-Fig](https://github.com/php-fig/fig-standards) with their [PSR-0](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-0.md) standard. Before the namespaces, your path-seperators were replaced by _, so in a structure like:

    includepath
    |---static
        |---myStatic.php
    |---abstract
        |myAbstract.php

you would access the files by calling *static_myStatic* and *abstract_myAbstract* (I know this is simplified a lot, but for those without knowing PHP it's a good way).

So if you have a structure like this:

    includepath
    |---static
        |---myStatic.js
    |---abstract
        |myAbstract.js

in your application, you can simply add this path to your load-path, and call the load function with the names *static_myStatic* or *abstract_myAbstract*

That is, where the whole thing comes from. It's a little confusing I guess, but after using it some time (described in another section) you'll see, how much this helps you out.
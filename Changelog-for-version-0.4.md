This release needed a looooooong time, but I had to do a lot of different stuff. But this release has some sugar, most of it is the new testing system. But there is some more, just read on.

There is a breaking change, but this is because (I'm honest) I didn't like the way I designed the API at the beginning. While writing the test spec (more on this topic in the changes) I was totally confused about this API, and decided to simplify it.

***

This is a preview of a changelog, the real changes might differ in the future.

***

## Changes ##

* **Changed testing system**: Now the testing system is not based on nodeunit anymore, it uses mocha instead. I wrote a complete new test spec in bdd expect style, using mocha and chai. This new test suite helps me with test coverage and is much better readable than the nodeunit tests. Writing tests is much easier for me, so it helps to prevent stupid mistakes and ensures API stability.
* **Restructured the repository**: The repository looked some kind of messy, so I restructured it. Now it's much better maintainable for me.
* **Arrays and null are not valid services anymore**: In old versions arrays and null were valid services. This was a bug, so now it's thrown as error.

## Breaking changes ##

* **$SERVICE.getServicesByType now returns only the services**: Yes, you read right. `$SERVICE.getServicesByType` now returns an array containing only the direct services, not wrapped objects. It was some kind of confusing for myself, that I returned wrapping objects on that, so I changed this to a more intuitive way.
* **$SERVICE.getServicesByType is now case-sensitive**: Before version 0.4 `$SERVICE.getServicesByType` was not case-sensitive. Now it is case-sensitive, because this is more logical.
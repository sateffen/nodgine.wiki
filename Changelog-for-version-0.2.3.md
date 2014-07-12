This update is just a small bugfix update, that fixes some spelling mistakes, and makes the nodgine compatible with NodeJS version 0.8 and 0.11. There are no changes you'll notice, just some under the hood fixes.

## Changes ##
* **Made nodgine compatible with NodeJS 0.8**: Cause of some API changes between NodeJS 0.8 and 0.10 the nodgine was only compatible with NodeJS 0.10. But now you can use 0.8 as well, if you have to stick to it.
* **Made nodgine compatible with NodeJS 0.11**: Cause of a change to NodeJS 0.11 (response.end('string') doesn't send the string anymore) the nodgine did not work with 0.11. Now I changed the internal data dispatching and everything works as intended. Hint: response.end('string') will continue to work with nodgine, even in 0.11.
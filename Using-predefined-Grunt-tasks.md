In this project I use grunt to automate some tasks, like generating a deployable version, running unittests or generate a YUIDoc documentation. But this automated tasks are not only for my personal use, you can use them as well when developing for the nodgine. So let's have a closer look at the predefined grunt tasks.

## Deploying ##
To deploy your version of the nodgine you can use the default task. You can do so by simply use

    grunt

without anything else. This will create a "dist"-folder inside your project-directory. Inside this folder everything needed for a working version can be found.

Before creating this directory it will first run all unittests, so you can be sure, that at least all with unittests detectable bugs are found.

## Generating YUIDoc documentation ##
Even thou I'm trying to create an extern documentation in this wiki, there is the possibility to use YUIDoc to create a documentation. If you comment your own additional code in YUIDoc style, you can use this to have a complete documentation. To do so, simply use

    grunt doc

This will create a deploy version in a dist-folder, and runs YUIDoc over this. This way the unittests won't get read and added to your documentation. The documentation will be created in a folder called "Docs". Captain Obvious did his job pretty well.

## Running the unittests ##
As last predefined grunt task I've got a unittesting one. For unittests I'm using nodeunit. The unittests are placed in the (Look there, Captain Obvious returned!) "Tests" folder.

To start the tests simply use

    grunt test

The results will get printed in the console.

Just a hint for writing unittests: Remember to use helpful assert-messages, so if a test fails, you'll find the reason even faster.
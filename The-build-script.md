Cause not everyone can look at the build-project at [codeship](https://www.codeship.io/projects/26367), I want to share my build-script with you this way. Althougth this is not directly a build, it's more an automatic test, but what ever :-D

If you think something is missing, that should be done as well, let me know. I tweak this script every now and then with helpful automatic bug-detection, but I'm not perfect.

### The setup script ###
    # install node versions
    nvm install 0.10.25
    nvm install 0.8.27
    nvm install 0.11.13
    # set default version
    nvm use 0.10.25
    # install dependencies
    npm install
    # Install grunt-cli for running your tests or other tasks
    npm install grunt-cli

### The build script ###
    # test nodejs 0.10
    nvm use 0.10.25
    grunt test
    # test nodejs 0.8
    nvm use 0.8.27
    grunt test
    # test nodejs 0.11
    nvm use 0.11.13
    grunt test

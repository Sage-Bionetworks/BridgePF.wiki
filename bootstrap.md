### Install/Setup Software

**git** - _Mac:_ There's already a git executable in /usr/bin. You'll need to run git once to initialize git and all the developer tools you'll need. _Linux:_ ???

**JDK 8** (http://www.oracle.com/technetwork/java/javase/downloads/index.html) - This is pretty much required for all Java development.

On a Mac, if you use Oracle Java, you need to install [Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files](http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html).

It may not be obvious where these JAR files need to be copied. You can start by searching for the existing files at the root of your file system:

    find . -name local_policy.jar

You're replacing `local_policy.jar` and `US_export_policy.jar` in these folders.

**IDE of your choice** - I like IntelliJ (https://www.jetbrains.com/idea/). Another popular choice is Eclipse.

**Play Framework** (https://www.playframework.com/) - Currently needed to run Bridge Server. There is no installer. You just download the ZIP file and unzip it to wherever you want to install it. Also add it to your PATH so you can run activator from the command-line and add the following to your env vars

SBT_OPTS="-Xmx2000M -Xss2M -XX:+UseConcMarkSweepGC -XX:+CMSClassUnloadingEnabled"

#### Install Ruby and SASS

    sudo apt-get install ruby
    sudo gem install sass

#### Install node and npm

    sudo apt-get install nodejs-legacy
    sudo apt-get install npm

This is easier on a Mac, just download the correct *.pkg file and install it.

#### Install and configure PhantomJS

    wget https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-1.9.7-linux-x86_64.tar.bz2
    tar xvf phantomjs-1.9.7-linux-x86_64.tar.bz2

Then add it to your path:

    export PATH=$PATH:~/path/to/phantomjs-1.9.7-linux-x86_64/bin
    source ~/.bash_profile

#### Install and configure the Play Framework

The Play Framework is a Scala and Java-based web application framework. We use the Java version of the framework. Create a directory somewhere in your home directory for all these dependencies.

    wget http://downloads.typesafe.com/play/2.2.3/play-2.2.3.zip
    unzip play-2.2.3.zip

Now add the Play Framework folder to your path

    vim ~/.bash_profile
    export PATH=$PATH:/relativePath/to/play
    :wq
    source ~/.bash_profile

Typing `play` on the command line should now get you a response from play, and the error "This is not a Play application!" Note: `source ~/.bash_profile` is only active in your current terminal session. You will need to run it again if you try this again after having closed your terminal.

#### Install Redis

    wget http://download.redis.io/redis-stable.tar.gz
    tar xvzf redis-stable.tar.gz
    cd redis-stable
    make
    cd src
    chmod a+x redis-server

At this point, from the `src` directory, **you should be able to run `./redis-server` to start Redis locally for development.** Other dependencies, such as Stormpath and DynamoDB, are used remotely in development.

#### Install git and clone BridgePF Repository

    sudo apt-get install git

Go to https://github.com/Sage-Bionetworks/BridgePF and log in using your Github user account.

Fork the project.

Navigate to the directory you want to serve as the parent folder for your project, and then execute:

    git clone https://github.com/<accountName>/BridgePF
    cd BridgePF
    git remote add upstream https://github.com/Sage-Bionetworks/BridgePF
    git fetch upstream develop
    git merge upstream/develop

Now you can build the web assets for the project. There are two web applications in the public folder of the server-side Play application (or more). (You may need to sudo the npm package manager).

    cd public
    npm install
    cd app
    npm install
    bower install
    cd ../neurod
    npm install
    bower install
    cd ../consent
    npm install
    bower install
    cd ../
    grunt
    cd ../

If Bower does not work, there may be permissions issues. Try running this again from the public/ folder:

    sudo npm install -g bower

If Grunt does not work, you may not have the cli installed. Try running this from the public/ folder:

    sudo npm install -g grunt-cli

#### Get a conf file

Finally, before Bridge will run, you will need a local `~/.bridge/bridge-server.conf` file with the passwords to the services the application uses (AWS, Stormpath, etc.). This is not in version control. If you work for Sage, contact a team member to get the contents of this file. If you are developing externally, you will need to create accounts and API keys with these external services in order for Bridge to work. See the `conf/bridge.conf` file for all the properties that are going to need to be created and set.

Now you should be able to run Play commands against the project, starting with `play test`. If that doesn't work, something else has to be installed or configured.

### Testing Bridge

* Navigate to the `bridge/` directory
* Run `play test`
* Then navigate to the `bridge/public/` directory
* Run `grunt test`

The Play framework runs all the Java tests under the test folder (both unit and integration tests), while the Grunt test runs the Jasmine (JavaScript) tests. These are all unit tests.
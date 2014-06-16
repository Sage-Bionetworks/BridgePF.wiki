### Getting a dev environment set up

This bootstrap was tested on a new Ubuntu 12.10 machine. On a Mac, use the package manager of your choice (e.g. brew). All of this is in the terminal, assuming you start in your home directory.

#### Install Java

    sudo apt-get install openjdk-7-jdk

On a Mac, if you use Oracle Java, you need to install [Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files](http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html).

#### Install node and npm

    sudo apt-get install nodejs
    sudo apt-get install npm

This is easier on a Mac, just download the correct *.pkg file and install it.

#### Install and configure the Play Framework

The Play Framework is a Scala and Java-based web application framework. We use the Java version of the framework. Create a directory somewhere in your home directory for all these dependencies.

    wget http://downloads.typesafe.com/play/2.2.2/play-2.2.2.zip
    unzip play-2.2.2.zip

Now add the Play Framework folder to your path

    vim ~/.bash_profile
    export PATH=$PATH:/relativePath/to/play
    :wq
    source ~/.bash_profile

Typing `play` on the command line should now get you a response from play, and the error "This is not a Play application!"

#### Install Redis

    wget http://download.redis.io/redis-stable.tar.gz
    tar xvzf redis-stable.tar.gz
    cd redis-stable
    make
    cd src
    chmod a+x redis-server

At this point, from the `src` directory, you should be able to run `./redis-server` to start Redis locally for development. Other dependencies, such as Stormpath and DynamoDB, are used remotely in development.

#### Install PhantomJS

*You may not need to do this. Try running npm install below, first, and see if it all works.*

Again, installing PhantomJS on a Mac is simpler, you can use the *.pkg that is provided. However, you will still need to add the `PHANTOMJS_BINARY_PATH` environment variable to your environment.

    wget https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-1.9.7-linux-x86_64.tar.bz2
    tar xvf phantomjs-1.9.7-linux-x86_64.tar.bz2
    vim ~/.bash_profile
    export PHANTOMJS_BINARY_PATH="/path/to/bin/phantomjs"
    :wq
    source ~/.bash_profile"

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
    npm install
    cd public
    bower install
    grunt
    cd ../

#### Get a conf file

Finally, before Bridge will run, you will need a local ~/.sbt/bridge.conf file with the passwords to the services the application uses (AWS, Stormpath, etc.). This is not in version control. If you work for Sage, contact a team member to get the contents of this file. If you are developing externally, you will need to create accounts and API keys with these external services in order for Bridge to work. See the `conf/bridge.conf` file for all the properties that are going to need to be created and set.

Now you should be able to run Play commands against the project, starting with `play test`. If that doesn't work, something else has to be installed or configured.

### Testing Bridge

* Navigate to the `bridge/` directory
* Run `play test`
* Then navigate to the `bridge/public/` directory
* Run `grunt test`

The Play framework runs all the Java tests under the test folder (both unit and integration tests), while the Grunt test runs the Jasmine (JavaScript) tests. These are all unit tests.

### Install/Setup Software

**git** - _Mac:_ There's already a git executable in /usr/bin. You'll need to run git once to initialize git and all the developer tools you'll need. _Linux:_ ???

**JDK 8** (http://www.oracle.com/technetwork/java/javase/downloads/index.html) - This is pretty much required for all Java development.

On a Mac, if you use Oracle Java, you need to install [Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html).

You need to install these JARs to $JAVA_HOME/jre/lib/security/ If that doesn't work for you, you can search for the existing files at the root of your file system:

    find . -name local_policy.jar

You're replacing `local_policy.jar` and `US_export_policy.jar` in these folders.

**IDE of your choice** - I like IntelliJ (https://www.jetbrains.com/idea/). Another popular choice is Eclipse.

**Play Framework** (https://www.playframework.com/) - Currently needed to run Bridge Server. There is no installer. You just download the ZIP file and unzip it to wherever you want to install it. Also add it to your PATH so you can run activator from the command-line and add the following to your env vars

SBT_OPTS="-Xmx2000M -Xss2M -XX:+UseConcMarkSweepGC -XX:+CMSClassUnloadingEnabled"

**Redis** - Used by Bridge Server as a cache. _Mac:_ "sudo port install redis". Type "redis-server" to start.

### Initial Setup

Checkout the BridgePF project from GitHub, either using "git clone" or by going through your IDE.

Before Bridge will run, you will need a local `~/.bridge/bridge-server.conf` file with the passwords to the services the application uses (AWS, Stormpath, etc.). This is not in version control. If you work for Sage, contact a team member to get the contents of this file. If you are developing externally, you will need to create accounts and API keys with these external services in order for Bridge to work. See the `conf/bridge.conf` file for all the properties that are going to need to be created and set.

Go to your BridgePF directory and run "activator compile" to make sure everything is set up properly. To run unit tests, "activator test" (this will take 20-30 min). To run Bridge Server, "activator run", then browse to http://localhost:9000/ to load the server.

### Debugging

Run "activator -jvm-debug 9999 run"

This will start the Bridge server running on port 9000 with remote debugging on port 9999. For examples of requests to send, see https://sagebionetworks.jira.com/wiki/display/BRIDGE/Bridge+REST+API. To send raw HTTP requests, use curl, wget, or a tool like Firefox Poster (https://addons.mozilla.org/en-US/firefox/addon/poster/).

### Old Stuff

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

#### Install git and clone BridgePF Repository

#### Get a conf file


### Testing Bridge

* Navigate to the `bridge/` directory
* Run `play test`
* Then navigate to the `bridge/public/` directory
* Run `grunt test`

The Play framework runs all the Java tests under the test folder (both unit and integration tests), while the Grunt test runs the Jasmine (JavaScript) tests. These are all unit tests.
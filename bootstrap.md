This bootstrap was tested on a new Ubuntu 12.10 machine. On a Mac, use the package manager of your choice (e.g. brew). All of this is in the terminal, assuming you start in your home directory.

#### Install Java

    sudo apt-get install openjdk-7-jdk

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




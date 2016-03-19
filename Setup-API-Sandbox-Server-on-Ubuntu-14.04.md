## Install Node.js

Node.js is available from the __[NodeSource](https://nodesource.com/)__
Debian and Ubuntu binary distributions repository
(formerly Chris Lea's Launchpad PPA). Support for this repository, along with its scripts,
can be found on GitHub at
__[nodesource/distributions](https://github.com/nodesource/distributions)__.

    $ curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -

    $ sudo apt-get install nodejs

## Install MongoDB Community Edition

According to https://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/#install-mongodb-community-edition

    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927
    echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list
    sudo apt-get update
    sudo apt-get install -y mongodb-org

Verify that MongoDB has started successfully

    tail /var/log/mongodb/mongod.log

This also shows the port number to be enabled on the Google Compute Engine firewall

    2016-03-17T20:38:48.814+0000 I NETWORK  [initandlisten] waiting for connections on port 27017

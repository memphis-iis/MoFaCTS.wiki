This is the administrator's guide to MoFaCTs. It contains information on how to set up MoFaCTs for production use, how to deploy changes to production, and some ideas for best practices of running MoFaCTs.  This guide assumes a dev/test OS of linux and a production OS of linux, though the general idea can be transferred to other OS's as well.

# How to set up MoFaCTs for production

Before deploying to production, a dev/test environment is needed.  At minimum there must be a tarball created from running meteor build in a dev/test environment. This tarball can be created from downloading the code from this repository and running meteor build ./ in the main mofacts/build directory.  Depending on the target production OS the flag --architecture os.linux.x86_64 is desirable as well.  Before running the build command however, there is one file which is missing from the repository code which is settings.json.  This file sets up environment variables for meteor.

A base settings.json file looks like this:

```
{  
    "logNotice": "Test Config",
    "public": {
        "testLogin": true
    },
    "owner": "<your login id>",
    "initRoles": {
        "admins": ["<your login id>"],
        "teachers": []
    }
}
```

The user specified as owner will be the owner of all tdf/stim files populated into the database from the filesystem.  Admins have additional privileges for administering the site and teachers have less privileges than admins but more than students for setting up classes, tdf assignments, and viewing progress reports.  In addition admins will receive error report emails (if the MAIL_URL variable is set up).

A more complete settings.json would look like this:

```
{   
    "MAIL_URL":"smtp://<smtp hostname>:<smtp port>", 
    "logNotice": "Production Config",
    "google": {
        "clientId": "<your google client Id>",
        "secret": "<your google secret>"
    },
    "owner": "<your email>@gmail.com",
    "initRoles": {
        "admins": ["<your email>@gmail.com"],
        "teachers": ["<teacher username>"]
    }
}
```

MAIL_URL is the smtp string for sending error report summary emails.  Note that AWS EC2 is blocked by default by most mail clients due to large amounts of spam received from those machines.

The google clientId and secret allow using google oauth to sign in to the system.  This is the preferred method of signin for admin/owner users.

Also note the lack of testLogin:true.  This should never be set to true in production.

initRoles specifies the initial roles for the system.  Only admins can promote users to admin/teacher so if there is no admin specified and no owner (who is an admin by default) then no users will be able to be promoted to admin/teacher from the website.

Once the tarball has been created for the correct target OS and transferred to the production server, there are a few more requirements for running MoFaCTs.

Node version 8.11.2 or greater must be installed on the server as well as npm version 5.6.0 or greater.  In addition mongodb must be installed and running and the MONGO_URL environment variable must be set to the location where mongo is running and passed in when running node.  By default meteor runs on port 3000.  If needed to run on another port either the PORT environment variable must be passed in when running node or a reverse proxy must be used (preferred).  The ROOT_URL environment variable must be set to the FQDN of the website running MoFaCTs and passed in when running node.

On the production server the tarball must be unzipped then `npm install` and `npm install bcrypt` must be run in the bundle/programs/server directory.  The environment variable METEOR_SETTINGS should be populated with the contents of settings.json on the production server (note that this should be different than the dev/test settings.json). Finally node must be run with all the previously mentioned environment variables set and pointed towards bundle/main.js, e.g. `node bundle/main.js`.  Note that this way of running MoFaCTs will stop working if there are any errors in the server side code that are encountered.  A better way to run MoFaCTs is discussed in the best practices section of this guide.

# How to deploy changes to production

Before deploying changes to production, the changes should be committed to a version control repository such as github.  After changes are committed, assuming the dev/test environment is running via the vagrant setup described in the [README](https://github.com/memphis-iis/mofacts-ies/blob/master/README.md) the `mofacts-vagrant-build.sh` script should be run to generate the source tarball.  If the target OS for production is not linux then this script should be edited accordingly.  After the tarball is created, it should be transferred to the production server (e.g. scp).  Updating the running code is as simple as killing the running node process, unzipping the new source tarball, and starting node again pointed at the new unzipped source code.

# Best practices for running MoFaCTs in production

The previous two sections describe the bare minimum to run MoFaCTs in production.  This section explains how MoFaCTs is currently run in production, which includes some additional resiliency and better practices.

* Mongodb should be set to run on startup (for instance via systemd or sysvinit).  
* Node being single threaded is bad at handling multiple incoming network requests at once and spinning off new threads for those requests.  As such it is better to run it behind a reverse proxy such as apache or nginx, which is designed for high performance with web requests.  In addition, because Node is single threaded running only one instance of Node will result in only one CPU core of the server being used for MoFaCTs.  Depending on the setup this may be less than ideal.  
* If multiple Node instances are run behind a reverse proxy, sticky sessions must be enabled due to the stateful nature of Meteor/MoFaCTs.  
* To prevent MoFaCTs from needing to be manually restarted when the server side code encounters an error it can be run with something as simple as forever.js (a node module) or as complicated as PM2 (another node module).  
* When running MoFaCTs, many environment variables need to be set up, the source tarball needs to be unpacked, the settings.json file needs to be loaded into an environment variable, the previous node process must be killed, and finally the new node process needs to be started.  To reduce errors in deployment and ensure reproducibility (as well as convenience) a deployment script should be utilized.  Here is the deployment script used in production now:

```
#!/bin/bash

################################################################
# Configuration

# variables used in this script
BUNDLE_NAME=mofacts.tar.gz
BUNDLE_POSTDEP=$BUNDLE_NAME.deployed
EXEC_USER=www-data

# parameters for meteor
# IMPORTANT - we will set other env vars in the execute function below
export MONGO_URL='mongodb://localhost:27017/MoFaCT' #Note this mongo instance is run on the same server as node
export ROOT_URL='<mofacts url>'
export BIND_IP='127.0.0.1'
export PORT='3000'

################################################################
# Initial checks

# Must be root or able to sudo as root
if [ "$(id -u)" != "0" ]; then
    echo "Not running as root - will test..."
    if [ "$(sudo id -u)" != "0" ]; then
        echo "You must be able to run sudo to run this script"
        exit 1
    fi
fi

################################################################
# Implementation as functions

# FUNCTION: Force shutdown of all nodejs processes
function force_shutdown() {
    echo "Killing node processes"
    sudo killall node
}

# FUNCTION: Deployment functionality
function deploy() {
    echo "Deleting previous bundle"
    sudo rm -fr bundle
    sudo -E rm -f $BUNDLE_POSTDEP

    echo "Expanding bundle " $BUNDLE_NAME
    sudo -E -u $EXEC_USER tar -zxf $BUNDLE_NAME

    echo "Renaming to " $BUNDLE_POSTDEP
    sudo mv $BUNDLE_NAME $BUNDLE_POSTDEP

    echo "Rebuilding bundle/programs/server"
    pushd bundle/programs/server
    sudo npm install
    sudo npm install bcrypt
    popd

    echo "Insuring ownership of all files"
    sudo chown -R $EXEC_USER:$EXEC_USER *
}

# FUNCTION: Execution functionality
function execute() {
    #Run as www-data
    echo "IMPORTANT: will execute as user " $EXEC_USER

    #We run as the EXEC_USER but maintain the current environment,
    #So we also need to reset anything needed by that user
    export HOME=$(pwd)

    # The settings file MUST exist - and then we put the contents in the
    # environment variable required by Meteor
    export SETTINGS_FILE=$HOME/settings.json
    if [ ! -f $SETTINGS_FILE ]; then
        echo "Could not find $SETTINGS_FILE"
        echo "Execution can NOT continue"
        exit 2
    fi

    export METEOR_SETTINGS=$(cat $SETTINGS_FILE)
    sudo -E -u $EXEC_USER forever start bundle/main.js
}

################################################################
# LOGIC

force_shutdown
if [ -f $BUNDLE_NAME ]; then
    deploy
fi
execute
```

Note that we run node as user www-data and use forever to keep meteor running even when errors are encountered.  Also note that we run the mongodb instance on the same server.  This script will keep a copy of the latest running code as mofacts.tar.gz.deployed and do all the required steps to update MoFaCTs after a new source code tarball is dropped into the same directory.  A better practice would be retaining previous versions of the tarballs after code updates are deployed so that you can rollback to the last good working version if the updated code contains bugs.  Another better practice would be using something other than forever to run MoFaCTs (this is currently planned).

In addition to the above some more best practices that we perform are:

* Making backups of the mongo database every week and storing them off the server so in case the server goes down we have both the code (from github) and the data (from the off server backups) required to restore MoFaCTs to working order.
* Making backups of the entire MoFaCTs server every so often - this is useful in case any config files aren't currently being backed up, or just in case we need to restore from a major malfunction quickly.
* Using ssl certificates and https for secure data transfer to/from MoFaCTs
* Using apache as a reverse proxy in front of node
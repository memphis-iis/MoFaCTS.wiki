This is the administrator's guide to MoFaCTs. It contains information on how to set up MoFaCTs for production use, how to deploy changes to production, and some ideas for best practices of running MoFaCTs.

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
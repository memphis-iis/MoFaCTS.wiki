This is the programmers guide to MoFaCTs.  It contains an overview of the basic architecture of MoFaCTs, an overview of the database structure, and general good to know information about the codebase.

# Architecture Overview

MoFaCTs is written in Meteor.js, a framework which is built on top of node and "compiles" down to node.  The default templating engine for Meteor, blaze, is used for the frontend.  Meteor has a number of default folders that are set up for the codebase.  They are:

* [client](https://github.com/memphis-iis/mofacts-ies/tree/master/mofacts/client) - all code that is delivered to and run client side for the website
* [client/views](https://github.com/memphis-iis/mofacts-ies/tree/master/mofacts/client/views) - the actual pages for viewing in the website.  Items can have .html, .js, or .css extensions.  For files with the same name and different extensions .html is the general page display html, .js is the javascript for running on that page, and .css is the stylesheets for styling that page.
* [common](https://github.com/memphis-iis/mofacts-ies/tree/master/mofacts/common) - code that can be accessed by either the client or server
* [private](https://github.com/memphis-iis/mofacts-ies/tree/master/mofacts/private) - files that are only accessible to the server process
* [public](https://github.com/memphis-iis/mofacts-ies/tree/master/mofacts/public) - files accessible to the client, e.g. media files
* [server](https://github.com/memphis-iis/mofacts-ies/tree/master/mofacts/server) - code run only on the server side

The general function of MoFaCTs is to allow students to study in a flashcard like environment by completing cloze items (aka stimuli).  Tdfs are the main "instructions" for how to present the individual stimuli, with stim files being the collection of actual stimuli.  There are generally two ways a student can begin practice of a tdf, either by selecting the tdf from the main profile page or by having it autoselected when the student navigates to the corresponding tdf's experiment link (which way depends on how the student logs in).  In either case the user will pass through [mofacts/client/views/profile](https://github.com/memphis-iis/mofacts-ies/blob/master/mofacts/client/views/profile.js) which sets up the initial tdf data for use in the study session (on experiment this is invisible to the user, but still happens).

* [mofacts/client/views/card](https://github.com/memphis-iis/mofacts-ies/blob/master/mofacts/client/views/card.js) is the most important page in MoFaCTs.  It handles presenting the study session and recording results.  [mofacts/client/views/profile](https://github.com/memphis-iis/mofacts-ies/blob/master/mofacts/client/views/profile.js) sets up the initial variables to tell card.js which tdf is selected and how to run it.  Once card.js is loaded a unit engine ([mofacts/client/lib/unitEngine.js](https://github.com/memphis-iis/mofacts-ies/blob/master/mofacts/client/lib/unitEngine.js)) is initialized to handle the state of the study session.  If a student has previously worked on the same tdf and not completed it then the previous interactions of the system (userTimesLog entries) are replayed up to the point where the student left off (card.js -> processUserTimesLog()), with each entry updating the state of the unit engine until we have the same state as was left off with.

* [mofacts/client/lib/router.js](https://github.com/memphis-iis/mofacts-ies/blob/master/mofacts/client/lib/router.js) handles associating views with url addresses.

* [mofacts/client/index](https://github.com/memphis-iis/mofacts-ies/blob/master/mofacts/client/index.js) is the main entry point page for the website.  It wraps the views in mofacts/client/views and has the main navigation bars.  In addition it initializes the client side code.

* [mofacts/client/views/signInOauth](https://github.com/memphis-iis/mofacts-ies/blob/master/mofacts/client/views/signInOauth.js) is the main signin page for admins.  It uses google oauth to login users with usernames being their gmail addresses.

* [mofacts/client/views/signIn](https://github.com/memphis-iis/mofacts-ies/blob/master/mofacts/client/views/signIn.js) is the main signin page for students.  If a student navigates to MoFaCTs from an experiment link, <site url>/experiment/<experimentTarget>, this page is presented.  Depending on the tdf for the experiment a password field will be presented and required or not.

* [mofacts/client/views/signInSouthwest](https://github.com/memphis-iis/mofacts-ies/blob/master/mofacts/client/views/signInSouthwest.js) is a special signin page for southwest students.  It allows them to select their instructor and class section so their data is presented to their instructor in the reporting pages.

* [mofacts/client/views/signUp](https://github.com/memphis-iis/mofacts-ies/blob/master/mofacts/client/views/signUp.js) allows users to create a new login for the system

* [mofacts/client/views/versionInfo.js](https://github.com/memphis-iis/mofacts-ies/blob/master/mofacts/client/views/versionInfo.js) is a page generated during the build process which records the current code version for use in debugging error reports.  This page will always be out of date except on the machine that last deployed to production.

* [mofacts/server/methods.js](https://github.com/memphis-iis/mofacts-ies/blob/master/mofacts/server/methods.js) is the main page for initializing the server.  Meteor.startup is the entrypoint for the server process and it reads the stim/tdf files from disk to initialize the database, sets up the server api calls available (Meteor.methods), creates the syncedCron jobs for sending out error reports, turk emails, health check, and logging the number of online users, among other things

In the top level code folder there are a few important files.  They are:

* [.provisioning_script.sh](https://github.com/memphis-iis/mofacts-ies/blob/master/.provisioning_script.sh) - this is the vagrant provisioning script which defines how vagrant will set up the vm for development/testing users (note that in production we just run on the host OS directly)

* [mofacts-vagrant-build.sh](https://github.com/memphis-iis/mofacts-ies/blob/master/mofacts-vagrant-build.sh) - the build file for deploying to production.  This creates versionInfo.js with the git info so that we can tell if a user is using a cached version of MoFaCTs.  It also ssh's to the vagrant machine and builds the node tarball for deployment to production

# Database Structure

MoFaCTs uses MongoDB as a database backing store.  As of writing there are 15 collections in the database.  They are:

* classes - definitions of instructor to student mappings along with assigned tdfs for that specific class (all students in the class are assigned the tdf)
* clozeEditHistory - record of stim manipulation in the content generation page, entries are generated for each new tdf/stim pair produced and contain a record of the original template clozes, the resulting clozes, and the edit history for individual clozes
* cronHistory - log of synchedCron job executions, not terribly important
* errorReports - each entry represents an error report submitted by a student as well as additional system information gathered at the time of error report submission.  The additional information includes all session variables (which includes the version of the code they're running), the last 1000 console.log entries for debugging purposes, the page the user was on, the user's userAgent string, and a bookkeeping entry to keep track of whether or not admins have been notified of the error report
* googleSpeechAPIKeys - collection for storing google speech api keys for individual users (now mostly unused due to design changes where we include speech api keys in tdfs for students to use)
* meteor_accounts_loginServiceConfiguration - collection for external authorization services configuration (don't touch this)
* meteor_oauth_pendingCredentials - collection for external authorization services requests (don't touch this)
* roles - collection defining roles in the system, currently only two exist - admin and teacher, in addition to the regular unprivileged role which is the default if no roles are assigned
* scheduledTurkMessages - collection for queueing messages to mechanical turk experiment users (don't touch this)
* stimuli - the stim files collection, this represents individual files which tdfs can use to select stimuli for a flash card like session.  This collection is initially populated with files in the mofacts/private/stims directory on first system startup, with the xml files in that directory being converted to json.  If already populated, on system startup files in mofacts/private/stims will update the collection.
* tdfs - the tdf files collection.  These are the main file that controls the user experience while studying with mofacts.  When a user selects something to practice, they are really selecting one of these tdf files to load.  Similar to stimuli, this collection is initially populated or updated with files in the mofacts/private/tdfs directory on system startup (these files also are xml which is converted to json).
* userMetrics - collection for a simplified performance overview of individual users.  Top level entry names are the user id.  Keys one level down are tdf filenames with the ending ".xml" converted to "_xml".  These represent performance in those tdfs.  Keys one level down from tdf filenames are the cluster index and items below this are performance on that given cluster.
* userProfileData - collection for user related metadata (don't touch this)
* userTimesLog - the main collection for recording user interactions with the system.  This records user actions at a fine level of detail.  This collection is replayed (inputted to the unit engine, more on that later) to resume interaction with an incomplete tdf session and to present student performance on reporting pages.  Top level entry names are student ids.  Keys one level down are tdf filenames with the ending ".xml" converted to "_xml" (like userMetrics).  Entries one level down from tdf filenames are detailed logs of everything a user does with the tdf from selection to completion.  The action key of bottom level entries describes the general system interaction happening (e.g. profile tdf selection means a user clicked a tdf on the main profile page or was auto directed to it from an experiment login, question means a stimulus was presented, answer means the user provided input or timed out, etc.).
* users - the main collection for defining system users.  This contains the timestamp of the last time a user logged in and their useragent on login.

# General codebase information

Session variables persist across the lifetime of the browser tab being open unless explicitly reset.  When adding a new session variable, it's generally desirable to add it to sessionCleanUp() in [mofacts/lib/sessionUtils.js](https://github.com/memphis-iis/mofacts-ies/blob/master/mofacts/lib/sessionUtils.js) as this function is called whenever session variables should be reset.

[mofacts/server/methods.js](https://github.com/memphis-iis/mofacts-ies/blob/master/mofacts/server/methods.js) has a function which publishes default collection data to the client.  This mostly only contains the logged in user's own information.  For data other than what is published by default, a server method call should be used (publishing entire collections is both bad security practice and slows down the entire website).

All files in mofacts/client/views are loaded simultaneously upon the user navigating to the website.  This means that any declarations in the global scope are immediately executed upon navigating to index{.js,.html}.  Therefore, it's best to initialize page data in the template's rendered or onrendered functions unless it is explicitly needed to be loaded before the user begins to navigate to the page.   In addition this means that global variables may conflict between any two pages so variables should be named uniquely for all pages.

Currently MoFaCTs targets ES6 (this is a specific standard version for javascript) so that users with older devices/browsers can use it.  Code in mofacts/server can use whichever ecmascript version desired as this doesn't affect user browser compatibility.

# Tests
MoFaCTS uses the [Mocha](https://atmospherejs.com/meteortesting/mocha) driver package and the [Chai](https://www.chaijs.com/) assertion library to implement unit and integration tests (currently a work in progress).  Tests in this codebase should be in a separate file in the same directory as the module and should use the naming convention `foo.tests.js`

To run tests* in Vagrant, use
```
TEST_WATCH=1 ./run_meteor test --driver-package meteortesting:mocha --settings ./settings.json
```

*The `--full-app` option may be used for integration testing, and `--once` may be used without the `TEST_WATCH` variable to execute tests one time.  Applications using Meteor >1.8.1 do not require `TEST_WATCH` to be set.

When writing tests, always use the `expect()` assertion style rather than `should()`.  This will ensure compatibility with Internet Explorer.
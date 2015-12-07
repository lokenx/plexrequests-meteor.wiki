# Windows

# Mac OS X

# Linux (Ubuntu, possibly others)

* Install meteor: 

_curl https://install.meteor.com/ | sh_

* Install 'git' if it is not installed already:

_sudo apt-get install git_

* Choose a location to install, /opt for instance, and clone into a directory:

_git clone https://github.com/lokenx/plexrequests-meteor plexrequests_

This will clone the project files into /opt/plexrequests

* If you won't be running plexrequests as root, and instead will be running it as the 'plex' id, change ownership of the directory:

_chown -R plex:plex /opt/plexrequests_

* Change to the plexrequests directory and start meteor:

_cd /opt/plexrequests_
_meteor_

* When Meteor has finished initializing, visit http://localhost:3000/admin and create the administrative ID. 
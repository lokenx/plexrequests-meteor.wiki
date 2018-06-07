# Windows (Copied from [here](https://www.reddit.com/r/PleX/comments/41qxh9/a_fairly_comprehensive_guide_on_how_to_install/))

1. Download git from [here](https://git-scm.com/downloads) and meteor from [here](https://install.meteor.com/windows). Windows might get pissy about git being smartscreen bla bla, just ignore that, as long as you got git from the official place. Also, meteor will ask if you want to make an account, don't do that.

2. Restart your machine.

3. From start, open up Git Gui

4. [Click](http://i.imgur.com/AIttgXT.png) "Clone Existing Repository"

5. For "Source Location", type in `https://github.com/lokenx/plexrequests-meteor.git`. For Target Directory, type in `C:/PlexRequests` or whereever you want plexrequests stored. It should look like [this](http://i.imgur.com/H0zItoh.png).

6. Open up the `C:/PlexRequests` (or whereever you used earlier) folder in windows explorer. Right click on some blank space and click New > Text Document

7. Title the new text document `PlexRequests.vbs`. Windows will say that if you change a file extension it might become unusable, just say yes.

8. Right click on `PlexRequests.vbs` and paste in the contents of [this](http://pastebin.com/raw/ZDsbzh49) page.

9. Go to File > Save. Click it.

10. Right click on `PlexRequests.vbs` and click create shortcut. 

11. Right click on the shortcut you just made and click `Cut`.

12. Hit the `Windows Key` and `R`. It should open a dialog box, in that box type in `shell:startup` and hit enter.

13. Paste that shortcut you just made in step 11.

14. Open the shortcut you just made.

15. In your browser, go to `localhost:3000` and finish the setup.

# Mac OS X

# Linux (Ubuntu, possibly others)

* Install meteor (current or known tested 1.2.1 based on README): 

`curl https://install.meteor.com/ | sh`

`curl https://install.meteor.com/?release=1.2.1 | sh`

* Install 'git' if it is not installed already:

`sudo apt-get install git`

* Choose a location to install, /opt for instance, and clone into a directory:

`git clone https://github.com/lokenx/plexrequests-meteor plexrequests`

This will clone the project files into /opt/plexrequests

* If you won't be running plexrequests as root, and instead will be running it as the 'plex' id, change ownership of the directory:

`chown -R plex:plex /opt/plexrequests`

* Change to the plexrequests directory and start meteor:

`cd /opt/plexrequests`

`meteor`

* When Meteor has finished initializing, visit http://localhost:3000/admin and create the administrative ID. 

# Running as a service with systemd

Plexrequests is easily run under systemd as a simple service under ubuntu and many other distributions:

* Step 1: 

Create the 'plexrequests.service' file in /etc/systemd/system and copy the following text into it:

    [Unit]
    Description=PlexRequest
    After=network.target
    
    [Service]
    User=plex 
    Type=simple
    WorkingDirectory=/opt/plexrequests
    ExecStart=/usr/local/bin/meteor
    KillMode=process
    Restart=always
    
    [Install]
    WantedBy=multi-user.target

# Raspberry PI  

Follow the instructions here: https://github.com/4commerce-technologies-AG/meteor to clone meteor  

When running the check for installed version, the script throws an error about curl and SSL. Add -k to each curl line in `installationdir/meteor` 

	`CHECK_TARBALL=$(curl -k --head --location --silent --insecure "$DEV_BUNDLE_URL_ROOT$TARBALL" --output /dev/null --write-out '%{http_code)}')`  

        `curl -k --location -# "$DEV_BUNDLE_URL_ROOT$TARBALL" >"$SCRIPT_DIR/$TARBALL$`  

        `curl -k --location -# "$DEV_BUNDLE_URL_ROOT$TARBALL" | tar -xzf - -C "$BUNDLE_TMPDIR"`  

        `CHECK_TARBALL=$(curl -k --head --location --silent --insecure "$DEV_BUNDLE_URL_ROOT$TARBALL" --output /dev/null --write-out '%{http_code}')`  

Afterwards, running `meteor --version` should work.  
Create a symlink from your install directory/meteor to `/usr/local/bin/meteor`.  
PlexRequests requires Node-sass wrapped to work with meteor. Create plexrequests/packages/scss and clone `https://github.com/fourseven/meteor-scss.git` to the downloaded PlexRequests/packages/scss directory. Verify ownership.  
Now run meteor in the plexrequests directory.
    
Notes: 

* If you get Error Code 1 when trying to start MongoDB, see here: https://github.com/meteor/meteor/issues/4019#issuecomment-142520772 for a quick fix.
* You may wish to edit the 'User=' entry to reflect which user will be running this daemon. 
* The 'WorkingDirectory' entry should point to where you installed plexrequests. 
* If meteor isn't installed to /usr/local/bin by default, change this location as well. Try running 'which meteor' from a bash prompt to find out where your instance of meteor lives.

* After you have saved the plexrequests.service file, ensure any manually-started versions of plexrequests are killed/stopped, and enter the following commands: 

`sudo systemctl daemon-reload`

`sudo systemctl enable plexrequests.service`

`sudo systemctl start plexrequests.service`

* Test your installation by visiting http://localhost:3000
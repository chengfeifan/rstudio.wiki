### Installing the Server

A debian package for RStudio Server is available for Ubuntu (version 10.04 or higher). You can download the package [[here|Downloads]]. You can then install the package from the command line using `dpkg`. For example, to install the 64-bit package:

```bash
sudo dpkg -i rstudio-server-0.9.0-amd64.deb 
```

To install on other systems you should download the [[source distribution|https://github.com/rstudio/rstudio/tarball/master]] and then follow the directions for configuring and building the server included within the [[INSTALL|https://github.com/rstudio/rstudio/blob/master/INSTALL]] file.

### Accessing the Server

By default RStudio runs on port 8787 and accepts connections from all remote clients. After installation you should therefore be able to navigate a web browser to the following address to access the server:

```bash
http://<machine-ip>:8787
```

RStudio will prompt for a username and password, and will authenticate the user by checking the system username and password database. Note that user credentails are encrypted using RSA as they travel over the network.

### Stopping and Starting the Server

If you installed RStudio using a package manager binary (e.g. a Debian package or RPM) then RStudio is automatically registred as a deamon which starts along with the rest of the system. On Ubuntu this registration is performed using an Upstart script at `/etc/init/rstudio-server.conf`. On other systems an init.d script is installed at `/etc/init.d/rstudio-server`.

To manually stop, start, and restart the server you use the following commands:

```bash
sudo rstudio-server stop
sudo rstudio-server start
sudo rstudio-server restart
```

### Changing Network Port and Address

After initial installation RStudio accepts connections on port 8787. If you wish to change to another port you should create an **/etc/rstudio/rserver.conf** file (if one doesn't already exist) and add a www-port entry corresponding to the port you want RStudio to listen on. For example:

```cfg
www-port=80
```

By default RStudio binds to addresss 0.0.0.0 (accepting connections from any remote IP). You can modify this behavior using the www-address entry. For example:

```cfg
www-address=127.0.0.1
```
Note that after editing the **/etc/rstudio/rserver.conf** file you should always attempt to restart the server to validate that your configuration entries were valid. If they aren't valid then an appropriate error message will be printed.

### Setting User Limits

There are a number of settings which place limits on which users can access RStudio and the amount of resources they can consume. This file does not exist by default so if you wish to specify any of the settings below you should create the file. 

To limit the users who can login to RStudio to the members of a specific group, you use the auth-required-user-group setting. For example:

```cfg
auth-required-user-group=rstudio_users
```

You can also limit the total memory, stack size, and number of simultaneous child processes for users using settings like the following:

```cfg
rsession-memory-limit-mb=4000
rsession-stack-limit-mb=10
rsession-process-limit=100
```

### Configuring R Session Behavior

There is a separate **/etc/rstudio/rsession.conf** configuration file that enables you to control various aspects of remote R sessions. These are especially useful if you have a large number of potentijal users and want to make sure that resources are balanced appropriately.

By default if a user hasn't issued a command for 2 hours RStudio will suspend that user's R session to disk so they are no longer consuming server resources (the next time the user attempts to access the server their session will be restored). You can change the timeout (including disabling it by specifying a value of 0) using the session-timeout-minutes setting. For example:

```cfg
session-timeout-minutes=30
```

You can limit the size of file uploads using the limit-file-upload-size-mb settings. For example:

```cfg
limit-file-upload-size-mb=100
```

If you are using the XFS filesystem and you have disk quotas enabled you can have RStudio notify the user when they are close to their soft and/or hard quota by specifying the limit-xfs-disk-quota settings. For example:

```cfg
limit-xfs-disk-quota=1
```

Finally, you can set the default CRAN repository for the server using the r-cran-repos setting. For example:

```cfg
r-cran-repos=http://cran.case.edu/
```
Note again that the above settings should be specified in the **/etc/rstudio/rsession.conf** file (rather than the aforementioned rserver.conf file).


### Managing Active Sessions

Thre are a number of  administrative commands which allow you to see what sessions are active and request suspension of running sessions (note that session data is not lost during a suspend).

To list all currently active sessions:

```bash
sudo rstudio-server active-sessions
```

To suspend an individual session:

```bash
sudo rstudio-server suspend-session <pid>
```

To suspend all running sessions:

```bash
sudo rstudio-server suspend-all
```

The suspend commands also have a "force" variation which will send an interrupt to to the session to request the termination of any running R command:

```bash
sudo rstudio-server force-suspend-session <pid>
sudo rstudio-server force-suspend-all
```

The force-suspend-all command should be issued immediately prior to any reboot so as to preserve the data and state of active R sessions accross the restart.

### Taking the Server Offline

If you need to perform system maintenance and want user's to receive a friendly message indicating the server is offline you can issue the following command:

```bash
sudo rstudio-server offline
```
When the server is once again available you should issue this command:

```bash
sudo rstudio-server online
```

### Upgrading RStudio Server

If you install RStudio using a package manager binary (e.g. a Debian package or RPM) and a version of RStudio Server is currently running on the system, then the current running version is automatically upgraded. This includes the following behavior:

- Running R sessions are suspended so that future interactions with the server automatically launch the updated R session binary
- Currently connected browser clients are notified that a new version is available and automatically refresh themselves.
- The core server binary is restarted






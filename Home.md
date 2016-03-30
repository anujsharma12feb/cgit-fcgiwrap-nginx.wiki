# Welcome to the cgit-fcgiwrap-nginx wiki!

## Step by step configuration of cgit on nginix web server:

***


Before starting configuration, make sure the following packages are installed on the system using your favorite package manager.

> `sudo apt-get update`

> `sudo apt-get install build-essential autoconf automake libtool libfcgi-dev spawn-fcgi libssl-dev nginx git-core`

### nginx:

[How to install nginx?](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-14-04-lts)

### fcgiwrap:

Now we need to install fcgiwrap. fcgiwrap is required to passes the request from nginx to the cgit.cgi script as nginx doesn't handle CGI.

> `git clone git://github.com/gnosek/fcgiwrap.git`

> `cd fcgiwrap/`

> `autoreconf -i` 

> `make`

> `sudo make install`

> `sudo cp fcgiwrap /usr/local/bin/`

### cgit:

Clone the cgit repository.

git clone git://hjemli.net/pub/git/cgit

or

git clone http://git.zx2c4.com/cgit/

Create a file called cgit.conf in the cgit directory with the following contents

> `prefix=/usr/local/cgit`

> `CGIT_SCRIPT_PATH=$(prefix)/bin`

> `CGIT_DATA_PATH=$(prefix)/share`

Now compile and install cgit as follows. This installs the cgit.cgi at /usr/local/cgit/bin and cgit.png & cgit.css at /usr/local/cgit/share.

> `cd cgit`

> `git submodule init`

> `git submodule update`

After running this command, it will add git://git.kernel.org/pub/scm/git/git.git to the .git/config file.
Replace the same "http://git.kernel.org/pub/scm/git/git.git"

> `make`

> `sudo make install`

**Configuration**

Now that we have installed nginx, fcgiwrap & cgit, let us configure our setup. Clone my repository if you don't want to type out the following configurations.

Create a file called cgit-fcgiwrap in the /usr/local/bin directory with the following contents. This will create a unix socket for nginx to pass the requests. You can refer to the file at below link:

[cgit-fcgiwrap](https://github.com/anujsharma12feb/cgit-fcgiwrap-nginx/blob/master/cgit-fcgiwrap)

Now let us create a script to automate the start/respawning of this script. Create a file cgit-fastcgi in the /etc/init.d directory with the kept in below file link cgit-fastcgi.

[cgit-fastcgi](https://github.com/anujsharma12feb/cgit-fcgiwrap-nginx/blob/master/cgit-fastcgi)

Make it executable and mark it to start at system boot.

`sudo chmod +x /etc/init.d/cgit-fastcgi`

`sudo update-rc.d cgit-fastcgi defaults`

Now create the nginx configuration for cgit. Create the file cgit in the /etc/nginx/sites-available directory with the content kept in below file link cgit.

[cgit](https://github.com/anujsharma12feb/cgit-fcgiwrap-nginx/blob/master/cgit)

Enable this site by running the following command

`sudo ln -s /etc/nginx/sites-available/cgit /etc/nginx/sites-enabled/cgit`

cgit requires a configuration file, /etc/cgitrc to inform it of the repositories and other configuration. So create a file cgitrc in the /etc directory with the following content at below link.

[cgitrc](https://github.com/anujsharma12feb/cgit-fcgiwrap-nginx/blob/master/cgitrc)

Here I have mirrored the cgit repository to /src/repositories/cgit.git and added that in the configuration. Lets go ahead and do that to complete the configuration.

> `sudo mkdir -p /srv/repositories`

> `sudo chmod ugo+rwx /srv/repositories`

> `cd /srv/repositories`

> `git clone --mirror http://hjemli.net/git/cgit`

> `sudo chown -R www-data:www-data /srv/repositories`

You could also create a new user to administer the repositories instead of giving everyone write permission to /srv/repositories.

Now restart nginx and start cgit-fastcgi to get the web interface running at http://localhost/git/.

> `sudo service nginx restart`

> `sudo service cgit-fastcgi start`
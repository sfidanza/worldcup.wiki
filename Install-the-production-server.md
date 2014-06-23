I am using Ubuntu 12.04 on my production server, so let's install the necessary pieces, namely git to grab the code, node.js to run it and nginx as frontal web server.

## Install git
There are plenty of tutorials everywhere, for example:
* https://www.digitalocean.com/community/tutorials/how-to-install-git-on-ubuntu-12-04

It is simple enough, so let's just go through it:

    sudo apt-get install git
    git config --global user.name "Your Name"
    git config --global user.email "youremail@domain.com"

Once this is done, we can clone the repository. Let's put it in the `/var/www/` folder, which may not exist yet:

    mkdir /var/www
    cd /var/www
    git clone https://github.com/sfidanza/worldcup2014.git

Now that we have the code, and the tool to update it (see [[Deploying with git]]), let's install what we need to run it.


## Install node.js
* https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager

On my server, this what I had to do:

    sudo add-apt-repository ppa:chris-lea/node.js
    sudo apt-get update
    sudo apt-get install python-software-properties python g++ make nodejs

You can test this by running

    node --version


## Install forever
To run the server, let's go in the `src/` folder and run node:

    cd /var/www/worldcup2014/src
    node index.js

However, for the production server, we want the process to not die in case something weird happens (uncaught exception or whatever). This can be done by using forever, which wraps the node launcher and restarts the process if it dies. It does not handle a server restart, but we will get to this later.

Forever is easily installed through npm:

    sudo npm install -g forever

You can now start the process, check it and stop it through:

    forever start index.js
    forever list
    forever stop index.js

One more detail: this worked because we are in the right folder (`src/`). If you were not, you know what I mean, including for stopping it. We will also need to restart it (to take an update into account), so it is better to have an identifier to reference it, which can be done using `--uid`:

    forever start --uid "worldcup2014" index.js
    forever restart worldcup2014
    forever stop worldcup2014

Note that you still need to be in the right folder to start the app (it would not work otherwise anyway, with the current code). But you can stop and restart it from anywhere.

References:
* https://github.com/nodejitsu/forever
* https://www.digitalocean.com/community/tutorials/how-to-host-multiple-node-js-applications-on-a-single-vps-with-nginx-forever-and-crontab


## Install nginx
Here again, you will find lots of details on the net, so here is the basic process:

    sudo apt-get install nginx
    sudo service nginx start

The second line starts nginx as a service. When you change the config (which is our next step), you need to reload nginx through:

    cd /etc/nginx
    nginx -s reload

The config file (in the repository: `conf/nginx-sites-available/worldcup2014`) needs to be copied to `/etc/nginx/conf.d/sites-available`. Then it needs to be enabled (by creating a symbolic link into `sites-enabled`):

    sudo ln -s /etc/nginx/sites-available/worldcup2014 /etc/nginx/sites-enabled/worldcup2014

This allows you to easily manage multiple sites independently, and activate/deactivate them easily. For reference, here is the basic configuration to get started:

    # the IP:port on which the node server is running
    upstream app_worldcup2014 {
        server 127.0.0.1:9090;
    }
    
    # the nginx server instance
    server {
    	listen 80;
    	server_name worldcup2014.dagobah-online.com; # trigger the server rule on this domain
    	
    	access_log /var/log/nginx/worldcup2014.access.log;
    	error_log  /var/log/nginx/worldcup2014.error.log;
    	
    	# static content
    	location /static/ {
    		root /var/www/worldcup2014/target/static;
    		rewrite ^/static/(.*) /$1 break;
    	}
    	
    	# pass the request to the node.js server
    	location / {
    		proxy_set_header X-Real-IP $remote_addr;
    		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    		proxy_set_header Host $http_host;
    		proxy_set_header X-NginX-Proxy true;
    		
    		proxy_pass http://app_worldcup2014/;
    		proxy_redirect off;
    	}
    }


## Make sure the server is started at boot
It would be a pain to have your site down if your server happens to reboot, and to have to ssh into it to restart the services. So let's make sure nginx and forever start on their own.

### nginx
It is pretty easy for nginx, and has likely be done by the install already. It is supplied with its own init script. Just run:

    update-rc.d nginx defaults

If it has been installed already, you will have this result:

    System start/stop links for /etc/init.d/nginx already exist

### Forever
For Forever, we will use Upstart, the more modern Ubuntu service manager. We need a custom upstart job, which you can find in the repository in `conf/upstart-job/worldcup2014.conf`. Here is the gist of it:

    #!upstart
    description "Upstart script for the worlcup2014 Node.js process"
    
    start on filesystem and started networking
    stop on shutdown
    
    # Forever will fork the Node.js process
    expect fork
    
    # Let's make sure we always have the right directory
    chdir /var/www/worldcup2014/src
    
    script
        exec forever start --uid "worldcup2014" index.js
    end script
     
    pre-stop script
        exec forever stop "worldcup2014"
    end script

Just copy it into the `/etc/init/` folder and it should kick in at next reboot.

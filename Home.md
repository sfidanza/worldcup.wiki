Additional topics to be detailed or analyzed:

* Install all basic pieces on Ubuntu server (nginx, node, git)
 - https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager
* Setup nginx and node.js to play together
 - https://gist.githubusercontent.com/natestarner/1998987/raw/e1e376b865cfe0f144c3e7f7298feb84c622b758/Nodejs%20Instructions
 - https://www.digitalocean.com/community/articles/how-to-host-multiple-node-js-applications-on-a-single-vps-with-nginx-forever-and-crontab
 - http://www.techrepublic.com/blog/linux-and-open-source/install-the-high-performance-nginx-web-server-on-ubuntu/
 - Use forever to have node running
	* http://blog.nodejitsu.com/keep-a-nodejs-server-up-with-forever/
	* https://github.com/nodejitsu/forever
	* https://www.digitalocean.com/community/articles/how-to-host-multiple-node-js-applications-on-a-single-vps-with-nginx-forever-and-crontab
	* install forever: sudo npm install forever -g
	* start app: forever start index.js
 - Look at other tools (upstart, monit?)
	* http://upstart.ubuntu.com/cookbook/
	* http://blog.fgribreau.com/2012/03/process-management-at-bringr.html
* Build the app using grunt
 - http://davidtucker.net/articles/automating-with-grunt/
 - http://www.sitepoint.com/writing-awesome-build-script-grunt/
 - jake vs grunt?
* Coding
 - handle requests, route, respond, plug middlewares
 - access DB, asynchronous callbacks and Promise
	* https://www.promisejs.org/
	* http://blog.parse.com/2013/01/29/whats-so-great-about-javascript-promises/
	* http://www.html5rocks.com/en/tutorials/es6/promises/
	* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise
	* http://gordonml.co.uk/post/promised-mongo-node-js-mongodb-and-promises
* Mobile
 - Serve specific templates and use a bit of responsive design for mobile web
	* http://docs.webplatform.org/wiki/tutorials/mobile_viewport
 - Develop a mobile app on Android
	* http://developer.android.com/develop/index.html
	* this is a mess, I do not understand how the interface coding can be so horrible, when it is so easy with html, css and javascript - just let me specify fragments directly in html/css!
	* I'll try a bit more...
* Signin with social networks
 - social login with Google via OAuth2
	* https://console.developers.google.com
* Support https
 - https://www.digitalocean.com/community/tutorials/how-to-create-a-ssl-certificate-on-nginx-for-ubuntu-14-04
	* The tutorial works on Ubuntu 12.04 as well
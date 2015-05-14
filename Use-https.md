## Support incoming https: define an SSL certificate
An SSL certificate does 2 things: it encrypts the client-server conversation, so nobody can eavesdrop on it, and it identifies your server to establish your identity. We will first define a private SSL certificate, which will answer the first point only (since you are most likely not a recognized certification authority), but that is the most important point. Then, we will use StartSSL to get a certified certificate.

### Define a private SSL certificate in Ubuntu for nginx
This is basically the process to follow (it works on Ubuntu 12.04 as well):
* https://www.digitalocean.com/community/tutorials/how-to-create-a-ssl-certificate-on-nginx-for-ubuntu-14-04

Edit: Note that you will want to generate a sha256 key, so here is what to do slightly differently for this:
* http://itigloo.com/security/generate-an-openssl-certificate-request-with-sha-256-signature/

Easy enough, let's get to the next step.

### Create a trusted SSL certificate in StartSSL
StartSSL provides free SSL certificates. You may want to use any other service, and maybe pay for it. From what I have seen around, StartSSL works fine and is a good way to learn free of charge. You first have to create an account there, confirm ownership of your domain name, and proceed to certificate creation (you can use the express lane to do everything in one wizard):
* https://www.startssl.com/
* http://www.troyhunt.com/2013/09/the-complete-guide-to-loading-free-ssl.html
* http://www.westphahl.net/blog/2012/01/03/setting-up-https-with-nginx-and-startssl/

When creating the certificate, you can skip the key creation, since you already have one. Back to your server, you should now create the certificate signing request (csr), specifying sha256 (if you did not do it yet):

    sudo openssl req -new -key nginx.key -sha256 -out nginx.csr

Then you can copy the contents of the `nginx.csr` file into StartSSL and finish the process. When you get your certificate (see the second link above from troyhunt.com), you will need to concatenate the 2 certificates in one file on your server. For example:
* `sudo nano worldcup2014.pem`
* copy the contents of your certificate (it has to be first)
* copy the contents of the “Class 1 Intermediate Server CA” certificate
* save the file

Then, just edit the nginx configuration to direct it to the new `worldcup2014.pem` file instead of `nginx.crt`. Test your site again in https: this time, your identity should be recognized.


## Configure nginx to force https
Now that you have a working https site, let's make sure it is used, and drop the http version. Why should you do that?
* https has only a very small overhead over http (test it, [gmail did it](https://www.imperialviolet.org/2010/06/25/overclocking-ssl.html))
* if you offer a login, your login fields have to use https (or [your users are not safe](http://www.troyhunt.com/2013/05/your-login-form-posts-to-https-but-you.html))
* if you offer https, I guess you think https is better for your users, so don't let them not use it
* if you do not need https for all pages, tweak the configuration below

So, let's see the nginx config to support both http and https:

    server {
    	listen 80;
    	listen 443 ssl;
    	server_name worldcup2014.dagobah-online.com;
    	ssl_certificate /etc/nginx/ssl/worldcup2014.pem;
    	ssl_certificate_key /etc/nginx/ssl/worldcup2014.key;
    	...

Now, to force https, we simply split the two `listen` rules, and force a 301 redirect:

    # the nginx http server instance, to redirect to https
    server {
    	listen 80;
    	server_name worldcup2014.dagobah-online.com;
    	return 301 https://$host$request_uri;
    }
    
    # the nginx https server instance
    server {
    	listen 443 ssl;
    	server_name worldcup2014.dagobah-online.com;
    	ssl_certificate /etc/nginx/ssl/worldcup2014.pem;
    	ssl_certificate_key /etc/nginx/ssl/worldcup2014.key;
    	
    	# Force https for standard compliant browsers (for 365 days)
    	add_header Strict-Transport-Security max-age=31536000;
    	add_header X-Frame-Options SAMEORIGIN;

The last two `add_header` lines deserve some explanation:
* the Strict-Transport-Security header (HSTS) tells the browser to always load this site in https. This way, once they visited your site once in https, your users will not even have the server round-trip to redirect.
 - https://developer.mozilla.org/en-US/docs/Web/Security/HTTP_strict_transport_security
* the X-Frame-Options header controls whether the browser allows your site to be displayed in an iframe.
 - https://developer.mozilla.org/en-US/docs/Web/HTTP/X-Frame-Options

Well, this should be enough to publish your secure web site. You have no excuse anymore to leave your users exposed! (sorry for that)

## Get an A+ grade on SSL Labs
* https://www.ssllabs.com/ssltest/analyze.html?d=worldcup2014.dagobah-online.com

I had two remaining issues after the above configuration (initially leading to an A- rating):

### Forward Secrecy
This is due to reordering of cipher suites by clients. It just takes a few rules in nginx.conf (makes sense to apply to all servers):
* https://community.qualys.com/blogs/securitylabs/2013/06/25/ssl-labs-deploying-forward-secrecy
* https://hynek.me/articles/hardening-your-web-servers-ssl-ciphers/

Check the second link above for the latest updates. For info, this is what I used (I disabled `SSLv3` because I do not support IE6):

    ssl_prefer_server_ciphers On;
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
    ssl_ciphers ECDH+AESGCM:DH+AESGCM:ECDH+AES256:DH+AES256:ECDH+AES128:DH+AES:ECDH+3DES:DH+3DES:RSA+AESGCM:RSA+AES:RSA+3DES:!aNULL:!MD5:!DSS;


### Session resumption
Enabling session resumption allows to improve https performance. It is done by a few more rules in nginx.conf:
* http://vincent.bernat.im/en/blog/2011-ssl-session-reuse-rfc5077.html
* http://tautt.com/best-nginx-configuration-for-security/

Again, what I used is:

    ssl_session_cache shared:SSL:50m;
    ssl_session_timeout 5m;


## Increase performance with SPDY
Setting up SPDY on nginx is easy and described here:
* https://chrislea.com/2012/11/16/speed-up-your-site-with-spdy-and-nginx/

You can have a look at this site to check your configuration:
* http://spdycheck.org/

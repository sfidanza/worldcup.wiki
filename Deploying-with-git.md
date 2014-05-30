## Basic goal
I have a project on github, I want to deploy it on a production server (mine is on a box in a hosting provider, to which I have ssh access - that should keep it generic enough). In the old days, I used FTP to copy the files, using a diff tool to do the sync. Now instead, I installed git on my server, declared it as a remote from my local repo, and push to it when I want to deploy a new release. A post-receive hook on the server takes care of whatever is needed after the update.

There are a number of good articles out there describing how to put in place the tool chain to deploy a website in production through git. The ones I used are:

* http://ryanflorence.com/simple-git-deployment/
* http://ryanflorence.com/deploying-websites-with-a-tiny-git-hook/

What I am documenting here are my thoughts on the strategy, and specifics of the process I put in place.

## Branching strategy
My first thought was to isolate the production code level. So I set up a `release` branch for this. I think it makes sense in complex projects, that you deliver your code in `master`, stabilize it, and merge it to `release` for the actual deployment. That allows you to easily patch your `release` branch if you have bugs in production, after `master` got some more commits. It also allows control when working with a team, where everyone can commit on `master`, and only a few people are handling the merge with `release`.

With this setup, I have set github as remote on `master`, and my production server as remote on `release`. However, this means that

* `release` is not pushed to github, or it would take a few more actions
* the release process is to tag `master`, merge with `release`, push `release` to production

Since the context here is quite simple, I actually tried what I did not want to do right away: remove `release` and only push `master` to production directly. That got me thinking back on my concepts.

* If you have a bug in prod, and you really need to branch out from the actual prod version, you can still create a branch at this stage, out of the release tag. That way, you only create it if/when you actually need it. _The drawback is that you then have a manual action on the server to checkout this new branch, and it comes at a time when you are in a hurry to fix an urgent issue._
* If you have a team committing, you control access to master instead. After all, this is what pull requests are for. _Of course, you may still need an integration branch, for stabilization, which means you would still have 2 branches_

So, I think I still keep my initial opinion in case you run into troubles, but I accept that the `master`-only approach makes sense by default, until you actually face issues. And you may never face them.


## Release a new version
Once the code level is ready for production, there is one more task to perform: tag (and document) the release. Here is what I have to do:

* `npm version minor -m "Release version v%s"`
 - more generally: `npm version [<newversion> | major | minor | patch]`
 - this updates package.json with the specified version
 - commits the change and tags the branch accordingly (a custom message can be set with -m "whatever")
* push the commit & tag to github (`git push github && git push github --tags`)
* push the commit & tag to production (`git push production && git push production --tags`)

References:
* https://www.npmjs.org/doc/cli/npm-version.html


## SSH keys
Weirdly, this is the part I struggled with. My local system is under windows, and a lot of the documentation is for linux, maybe that's a reason. Anyway, once I forced myself to think a bit, play with putty/puttygen/pageant (and read the help file!), it was not so hard to get it working.

* https://help.ubuntu.com/community/SSH/OpenSSH/Keys
* Putty help file
* http://guides.beanstalkapp.com/version-control/git-on-windows.html

First, I managed to set the private ssh key correctly in putty, and it is used when pushing through git extensions, which has references to the putty utilities. However, it still failed through the command line (still asking for password). What I had missed was to set the GIT_SSH environment variable correctly (`GIT_SSH=c:\Program Files\Putty\plink.exe`). This is done by git extensions installer if you choose putty as SSH client, but I guess I chose openSSH at the time.

With this, I got it to work in command line as well, when pageant is started, and the key loaded. However, this is not needed when pushing through git extensions: pageant would be started and the key loaded transparently if not there. Since the key is referenced in the git config, I would hope the command line `push` would do the same. So I added pageant to my windows startup, auto-loading my key. Good enough for now.


## Post-receive tasks
Here is my post-receive hook:

    #!/bin/sh
    cd ..
    GIT_DIR='.git'
    umask 002 && git reset --hard
    npm install
    grunt
    forever restart worldcup2014 

The first part is taken directly from Ryan Florence's example. The `git reset --hard` is what resets the working directory to the exact state that I pushed. Since the branch is checked out in the working dir, I had to tweak `receive.denyCurrentBranch` on the server, to avoid getting blocked at push time:

    git config receive.denyCurrentBranch ignore

Then, `npm install` and `grunt` update the remote working dir with possible new dependencies, and rebuild the application static files.

Last, `forever restart worldcup2014` reloads the main script in node, using [forever](https://github.com/nodejitsu/forever). It assumes that node is started with:

    forever start --uid "worldcup2014" index.js

Note that it seems (it does work, but maybe there would be cases it does not) that I can easily run the post-receive hook manually:

    .../worldcup2014/.git$ bash hooks/post-receive

Do not forget to make it executable once created, or it will never trigger:

    chmod +x .git/hooks/post-receive

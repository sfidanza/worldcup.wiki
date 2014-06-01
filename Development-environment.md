## Eclipse integration

I am using Eclipse (4.2.2 at the time), and I am used to have build tools right a few clicks away in my IDE. This is why I use an IDE after all. I typically use a maven/ant build, so I usually integrate my build tools through an ant view in Eclipse. In one click, I can then launch a build of statics, deploy to my local server, launch jshint or js unit tests.

With Grunt, the idea is to use the external tools instead. This is very well explained in this article:
- http://paultavares.wordpress.com/2014/01/06/setup-an-eclipse-run-external-tool-configuration-for-grunt/

About colors in the console, I installed the following plugin in Eclipse, and voilà, colors are working (almost, I assume some are not set using ANSI characters and so do not appear):
- http://mihai-nita.net/2013/06/03/eclipse-plugin-ansi-in-console/

My tasks setup is then the following:
- Grunt (since I plugged the default build on the default task)
- Grunt <prompt> (to allow for prototypical tasks like `minify` or `csslint`)
- nginx start (I actually start it a different way - see below - but I use reload and stop)
- nginx reload
- nginx stop
- release version

Here is my cmd argument for the "release version" shortcut (I like that the post-receive tasks on my production server actually appear in the Eclipse console, so I see right away if something goes wrong):

    /k grunt
     && npm version ${string_prompt: version (major, minor, patch, <x.x.x>):minor} -m "Release version v%s"
     && git push github master --tags
     && git push production master --tags
     && exit

The thing I liked about the ant scripts was that you can commit them in your project, so the team can share them. You just have to import them in Eclipse. It is a bit more confusing with the external tools config (which you can still import and export, but you don't actually run in place, so if you change it, you have to re-export it to the project). However, it is not project-specific, a bit like the formatters, so you just need to share them with your team globally.

### Nodeclipse
I installed several plugins from [Nodeclipse](http://www.nodeclipse.org). In particular to get the debugging features in my node.js server code. It gets a bit to get used to (the code is duplicated in a new debug workspace at debug time), but everything is quite simple and works fine. You just have to load the node process in debug mode as well (`node --debug index.js` --- same with `nodemon`).

Apart from debugging, there are a bunch of plugins that look interesting (including "ANSI Console" that I mentioned above). For example, the jshint plugin gives you the jshint warning at code time instead of build time, right as warnings in the code (even if I would like it to read my existing jshintrc files in subfolders --- one for client, one for server --- instead of having to add one global). The markdown editor and viewer allow me to see at edit time what my readme.md will look like.

Check their download page for instructions and details.


## Multiple consoles - ConEmu
When I started the move to node.js, then nginx, then grunt, I worried about the number of consoles I had to keep around.
- first, my node process, running `node index.js`, then stopping and restarting with each change
- `start nginx`, and `nginx -s reload` each time I changed the routing config
- a console at the project root to `grunt`, or `npm install` or such
- another one to `grunt watch` (which in effect removes the need to `grunt` for building statics)
- one to run mongod (I do not want to have it always running as a service)
- ssh to my production box to tweak config or check stuff

Lucky for me, I had already adopted Git Extensions, so I did not need a console for that. I apologize to all command line lovers out there. Don't get me wrong, I have nothing against it, but I always feel that the less I type or click, the better. I feel even worse about a GUI that would make me click too much.

The `grunt watch` console above is already a much better way of handling updates, namely running `grunt` every time I want to test client-side changes. I still need to do the same on the server side. Still, I need a way to control the console, and not have to open them manually one by one when I start working.

Looking around, I found a great app, ConEmu, a multi-tab console emulator:
- https://code.google.com/p/conemu-maximus5/

With it, I have setup a group of tabs, with nginx, node, `grunt watch`, mongod (these 4 sit in a 2x2 split console) and the main cmd line in the project root to do whatever else. To start my work, I now only need to start Eclipse, and start ConEmu on this tab group (which I can even do through the jump list). This automatically starts everything. As a bonus, I have setup another task to start putty on my production box, so this gives me a multi-tab putty as well, another thing I had been looking for.

For reference, here is my task setup (mongod has to be started before node or the app will not be able to connect):

    cmd /K "cd /d Y:\Stephane\System\Apps\nginx" & start nginx "-new_console:t:nginx"
    cmd /K "cd /d Y:\Stephane\System\Apps\mongodb\bin" & mongod --dbpath Y:\Stephane\localhost\mongodb "-new_console:s1TV:t:mongoDB"
    cmd /K "cd /d Y:\Stephane\localhost\node\worldcup2014\src" & nodemon --debug index.js "-new_console:s1TH:t:node"
    cmd /K "cd /d Y:\Stephane\localhost\node\worldcup2014" & grunt watch "-new_console:s2TH:t:watch"
    >cmd /K "cd /d Y:\Stephane\localhost\node\worldcup2014" "-new_console:t:build"

I use [nodemon](http://nodemon.io) to run the node app, so that it watches the `server/` folder and transparently reloads the server itself. No need to do it manually every time (and no forgetting anymore). The folder to watch is indicated inside `src/nodemon.json`. To install nodemon (using npm), just run:

    npm install -g nodemon

I also launch the process with `--debug` to be able to debug through Eclipse. The port is 5858 by default, and I don't need to change it (--debug[=port]). I use the nodeclipse plugins (see the Eclipse section above), which works correctly. It is weird however that it generates a new fake workspace on which to debug, which means you have to set breakpoints on this new set of files, that you access through the project explorer in the debug perspective.

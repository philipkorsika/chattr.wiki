chattr is a minimalist, zero-security web chat program.

## Requirements
It's only tested on Linux, but should run anywhere you can install the following:
 - python-2.x
 - bottle.py
 - gevent

It is recommended that chattr be run behind a reverse proxy such as nginx. 

## Security
chattr is a deliberately hostile environment. The ability for users to add .css and .js into the current room to customize the environment is a core feature and will not be restricted. This does mean that it is as untrusted as any random internet page (including the ability to run arbitrary .js). User discretion is advised.  

The server should only relay messages between active clients. It is intended as a minimal, secure[0] core, and should rarely have new features added. 

The default server at http://chattr.nz/ does not implement SSL so as not to provide the false impression of security. 

[0]: It has not undergone a proper security review. It is recommended it be run in a sandboxed environment. 

## Anonymity
chattr does not implement authentication features. If this is required, configure this in your reverse proxy. Note that due to the built-in script execution functionality granted to all users, it is not possible to reliably lock users to a particular color/id, only to limit access to a set group. 

User IDs are stored in the form of a color cookie, and thus can be edited/impersonated by a competent user. 

While chattr does not forward information regarding source IP addresses, etc, the scripting functionality allows a malicious user to obtain this data using JavaScript. If you are concerned, sandbox the client (or use a client that doesn't support JavaScript. The chattr API is very simple and can be driven with curl, etc). 

A limited backlog of messages is stored on the server per-room, and rooms are deleted after 3 days without activity (by default). Server storage of conversations is relatively ephemeral. However there is no way to limit other clients from recording and storing conversations, in the worst-case through the analog loophole.  

## Design
chattr is intended to be minimalist. We attempt to keep the client (`static/room.html`) and server (`server.py`) each below 100 lines, although this goal is not always met. The intention is for users to customize their environments through the use of user-based "plugins" and room-based "decorations", some of which are hosted on the server by default, with others being hosted as static files on any network-accessible web server. As such, feature requests or patches for the core `room.html` client will not be accepted unless they are minimal hooks which enable implementing a feature as a plugin/decoration. 

### Plugin Manager
The plugin manager allows user-specific functionality to customise your client instance for your liking. This can be enabled on the home page of your instance. On the backend, this is just a cookie which stores a JSON list of .js URLs to be included on client start. The plugin name is automatically determined from the file's `basename`: for example, the Plugin Manager is itself a plugin, called `plugin-manager.js`!

### Room Decorations
This feature is not implemented yet; the design needs to be thought through. The intention is to allow users to pin certain messages so they do not time out (this could also be implemented as a single modifiable "topic" message). These can be used for permanent customisations on a per-room basis (such as setting a background color, numbering lines, etc). 

Note that this feature would require server-side changes, and as such needs serious consideration. 

A mechanism would also need to be included for resetting buggy rooms so they don't become inaccessible. 
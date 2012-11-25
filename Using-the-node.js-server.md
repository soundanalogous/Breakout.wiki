A node.JS-based server is also included with Breakout. In addition to native websockets, this server provides fallbacks to Flash and xhr-polling (via [socket.io](https://github.com/LearnBoost/socket.io)) in the case that a browser does not support native websockets. It may also be more convenient for users who want to modify the server.

The following instructions assume you're familiar with node.JS and installing npm modules. If you're not familiar with node, please see the [node.JS home page](http://nodejs.org/) for information.

The latest version of server.js has been tested successfully with node 0.8.6 in mac OSX Lion and Snow Leopard. I have not yet tested under Linux or Windows.

Navigate to Breakout/node_server/ and type: `npm install` to install the dependencies.

Windows users, refer to the [readme](https://github.com/voodootikigod/node-serialport) for node serialport before installing. I have not had any luck getting node serialport to work in Windows 7 (but that does not mean all hope is lost).

You can alternatively install the breakout-server npm package: `npm install breakout-server` from outside of the Breakout directory (for example to create a new project). This will install server.js and the 4 dependencies. Keep in mind that this is a script, not a library so don't install it globally. It's also probably more helpful for people starting a new Breakout project from scratch.

1. Wire some hardware components to your Arduino see [schematics](http://breakoutjs.com/examples/schematics.pdf)
2. Navigate to `Breakout/firmata/AdvancedFirmata` and open AdvancedFirmata.ino in the Arduino IDE (1.0 or higher). Compile and upload the to your board.
3. Navigate to `Breakout/node_server/` and run `node server.js --help` to view the command line options.
4. The default serial port is /dev/tty.usbmodemfd121 if your Arduino board is connected to different port (get this by typing: `ls /dev/tty.*` in the terminal in OS X, or get it from the Arduino IDE under Tools -> Serial Port) you can add the command line argument: `-p /dev/tty.usbmodemfd131` (or whatever your unique port is). To permanently change the default port, modify line 20 in the server.js file.
5. Run `node server.js` (plus any optional command line arguments) to start the server. If you are trying to run an example, then use `node server.js -d ../` to set the path to the Breakout root directory.
6. Verify that the server is running, you should see "info - socket.io started  Server is runnint at: http://localhost:8887 -> CTRL + C to shutdown" in your terminal.
7. Load an example in your browser: [http://localhost:8887/examples/getting_started/hello_world_node.html](http://localhost:8887/examples/getting_started/hello_world_node.html)

To run any additional example files with the node server, include `<script src="../../socket.io/socket.io.js"></script>` before the Breakout.js script in the example file (the path should be relative to the root web directory, which is either the location of server.js or an alternate location that you specify with the -d command line option when running server.js). The socket.io.js file is included automatically by the server so you do not need to include it separately in your project (unless you are hosting your static files on a separate server, in which case you can get the socket.io client library here: [https://github.com/LearnBoost/socket.io-client](https://github.com/LearnBoost/socket.io-client)). Make sure the network port in the IOBoard constructor is 8887 or any other value you set in the server.js file. See lines 58 and 76 in hello_world_node.html for an example.

If you're looking for a pure node.js implementation for Arduino, please see [firmata](https://github.com/jgautier/firmata) and [johnny-five](https://github.com/rwldrn/johnny-five).
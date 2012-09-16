A node.JS-based server is also included with Breakout. In addition to native websockets, this server provides fallbacks to Flash and xhr-polling (via [socket.io](https://github.com/LearnBoost/socket.io)) in the case that a browser does not support native websockets. It may also be more convenient for users who want to modify the server.

The following instructions assume you're familiar with node.JS and installing npm modules. If you're not familiar with node, please see the [node.JS home page](http://nodejs.org/) for information.

The latest version of server.js has been tested successfully with node 0.8.6 in mac OSX Lion and Snow Leopard. I have not yet tested under Linux or Windows.

The server code depends on 4 node modules: [node-serialport](https://github.com/voodootikigod/node-serialport), [socket.io](https://github.com/LearnBoost/socket.io), [express](https://github.com/visionmedia/express) and [commander](https://github.com/visionmedia/commander.js). Navigate to Breakout/node_server/ then install the modules: `npm install serialport socket.io express commander`

1. Wire some hardware components to your Arduino see [schematics](http://breakoutjs.com/examples/schematics.pdf) included with the examples, open Arduino (1.0 or higher) and load StandardFirmata (File -> Examples -> Firmata -> StandardFirmata).
2. Navigate to `Breakout/node_server/` and run `node server.js --help` to view the command line options.
3. The default serial port is /dev/tty.usbmodemfd121 if your Arduino board is connected to different port (get this by typing: `ls /dev/tty.*` in the terminal in OS X, or get it from the Arduino IDE under Tools -> Serial Port) you can add the command line argument: `-p /dev/tty.usbmodemfd131` (or whatever your unique port is). To permanently change the default port, modify line 20 in the server.js file.
4. Run `node server.js` (plus any optional command line arguments) to start the server.
5. Verify that the server is running, you should see "info - socket.io started  Server is runnint at: http://localhost:8887 -> CTRL + C to shutdown" in your terminal. If not make sure your arduino board is connected and that you have installed Node.js correctly (read the [Node.js wiki](https://github.com/joyent/node/wiki)) and entered the serial port for your Arduino in the server.js file or passed it in via the -p option when starting up the server.
6. Load an example in your browser: [http://localhost:8887/examples/getting_started/hello_world_node.html](http://localhost:8887/examples/getting_started/hello_world_node.html)

To run any additional example files with the node server, include `<script src="../../socket.io/socket.io.js"></script>` before the Breakout.js script in the example file. Make sure the network port in the IOBoard constructor is 8887 or any other value you set in the server.js file. See lines 58 and 76 in hello_world_node.html for an example.

If you're looking for a pure node.js implementation for Arduino, please see [firmata](https://github.com/jgautier/firmata) and [johnny-five](https://github.com/rwldrn/johnny-five).
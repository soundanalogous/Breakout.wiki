A node.JS-based server is also included with Breakout. In addition to native websockets, this server provides fallbacks to Flash and xhr-polling (via [socket.io](https://github.com/LearnBoost/socket.io)) in the case that a browser does not support native websockets. It may also be more convenient for users who want to modify the server.

The following instructions assume you're familiar with node.JS and installing npm modules. If you're not familiar with node, please see the [node.JS home page](http://nodejs.org/) for information.

The latest version of server.js has been tested successfully with node 0.8.6 in mac OSX Lion and Snow Leopard. It is not currently supported for Windows (support will be added once the node-serialport module is working in Windows - see this thread: https://github.com/voodootikigod/node-serialport/issues/24#issuecomment-3474419. I have not yet tested under Linux.

The server code depends on 3 node modules: [node-serialport](https://github.com/voodootikigod/node-serialport), [socket.io](https://github.com/LearnBoost/socket.io) and [commander](https://github.com/visionmedia/commander.js). Navigate to Breakout/node_server/ then install each module.

1. Wire some hardware components to your Arduino see [schematics](http://breakoutjs.com/examples/schematics.pdf) included with the examples, open Arduino (1.0 or higher) and load StandardFirmata (File -> Examples -> Firmata -> StandardFirmata).
2. Open Breakout/node_server/server.js and replace the serial port string on line 30 with the serial port of your connected Arduino board (you can get in osx by typing: ls /dev/tty.* in the terminal, or you can get it from the Arduino IDE under Tools -> Serial Port).
3. Navigate to Breakout/server/node_server/ and run the following command in your terminal: node server.js
4. Verify that the server is running, you should see "info - socket.io started" in your terminal. If not make sure you have installed Node.js correctly (read the [Node.js wiki](https://github.com/joyent/node/wiki)) and entered the serial port for your Arduino in the server.js file.
5. Load an example in your browser: "http://localhost:8887/examples/getting_started/hello_world_node.html"

To run any additional example files with the node server, add socket.io.js before the Breakout.js script in the example file. Make sure the network port in the IOBoard constructor is 8887 or any other value you set in the server.js file, and set the 3rd parameter of the IOBoard constructor to true. See lines 57 and 79 in hello_world_node.html for an example.'

If you're looking for a lightweight, pure node.js implementation for Arduino, please see [this project](https://github.com/jgautier/firmata).
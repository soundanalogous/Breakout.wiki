A node.JS (and [socket.io](https://github.com/LearnBoost/socket.io)) based server (providing http and websockets) is also included with Arduino-JS. This server provides fallbacks to Flash and xhr-polling in the case that a browser does not support native websockets. It may also be more convenient for users who want to modify the server.

The following instructions assume you're familiar with node.JS and installing npm modules. If you're not familiar with node, please see the [node.JS home page](http://nodejs.org/) for information.

The latest version of server.js has been tested with node 0.6.4 in mac OSX Lion and Snow Leopard. It is not currently supported for Windows (support will be added once the node-serialport module is working in Windows). I have not yet tested under Linux.

The server code depends on 2 node modules: [node-serialport](https://github.com/voodootikigod/node-serialport) and [socket.io](https://github.com/LearnBoost/socket.io). Navigate to Arduino-JS/server/ then install each module.

1. Wire some hardware components to your Arduino (see schematics included with the examples), open Arduino 1.0 and load StandardFirmata (File -> Examples -> Firmata -> StandardFirmata).
2. Open Arduino-JS/server/server.js and replace the serial port string on line 31 with the serial port of your connected Arduino board (you can get in osx by typing: ls /dev/tty.* in the terminal, or you can get it from the Arduino IDE under Tools -> Serial Port).
3. Navigate to Arduino-JS/server/ and run the following command in your terminal: node server.js
4. Verify that the server is running, you should see "info - socket.io started" in your terminal. If not make sure you have installed Node.js correctly (read the [Node.js wiki](https://github.com/joyent/node/wiki)) and entered the serial port for your Arduino in the server.js file.
5. Load an example in your browser: "http://localhost:8887/examples/node/filename.html"
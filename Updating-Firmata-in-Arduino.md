In order to use an Arduino Leonardo board you need to update the Firmata library in your Arduino application. First download or clone the latest version of [Firmata](https://github.com/firmata/arduino/downloads). Next, see the instructions below for your OS:

## OSX
1. Navigate to the Arduino application.
2. Right-click on the Application icon and choose 'Show Package Contents'
3. Navigate to: Contents/Resources/Java/libraries/ and replace the existing Firmata directory with the one you downloaded.
4. Attach the Leonardo board to your computer and open the Arduino application.
5. Navigate to: Breakout/firmware/AdvancedFirmata/.
6. Compile and upload AdvancedFirmata.ino to your board.

## Windows or Linux
1. Navigate to the Arduino application folder on your hard drive.
2. Open the libraries folder and replace the existing Firmata directory with the one you downloaded.
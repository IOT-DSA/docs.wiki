# DSA Server Installation

## Downloads Page
Use this page to download DSA Server: http://get.iot-dsa.org/

## Requirements

### Dart VM
DSA Server requires Dart VM to run broker and Dart DSLinks. When you download the server using the downloads page above the Dart VM is going to be packaged with the server and doesn't require any additional installation steps. If you need to manually download Dart VM distribution follow the steps on [this page](https://dart.dev/tools/sdk/archive). Supported Dart VM versions are 1.19.1 - 1.24.1.

### Java VM
All the Java DSlinks require Java Virtual Machine to run. Please follow the installation steps for your platform:
* [Oracle Java](https://www.java.com/en/download/help/index_installing.xml?os=All+Platforms&j=8&n=20)
* [Open JDK](https://openjdk.java.net/)
* [Amazon Corretto](https://aws.amazon.com/corretto/)

Java 8 is the required version to run DSLinks and [Java SDK](https://github.com/IOT-DSA/sdk-dslink-java).

### Node.JS
When using JavaScript DSLinks developed with JavaScript SDK you might need to install Node.js. Use [this page](https://nodejs.org/en/) to download and install the version for your platform.

### Hardware

## Linux
Installation steps:
1. Extract the ZIP file provided by the Get DSA Packager.
1. Open a Terminal and change to the `dglux-server` directory in the extracted ZIP location.
1. Run the following commands:
```
chmod 777 bin/*.sh
./bin/daemon.sh start
```
You will be able to access DGLux at http://localhost:8080. Default credentials are: **dgSuper** / **dg1234**

## Windows
Installation steps:
1. Extract the ZIP file provided by the Get DSA Packager.
1. Navigate to the `dglux-server` folder in the extracted ZIP location.
1. Open a new Command Prompt here.
1. Run the following command:
```
bin\daemon.bat start
```
You will be able to access DGLux at http://localhost:8080. Default credentials are: **dgSuper** / **dg1234**

### Install as Windows Service


## macOS

## RaspberryPi


### 1. Installing Node.js on a Raspberry Pi 3

* Install Node.js v4.7.0

```sh
$ wget https://nodejs.org/dist/v4.7.0/node-v4.7.0-linux-armv7l.tar.gz
$ tar -xvf node-v4.7.0-linux-armv7l.tar.gz
$ cd node-v4.7.0-linux-armv7l
$ sudo cp -R * /usr/local/
```
 * To check Node.js and npm are properly install
```sh
$ node -v
v4.7.0
```
```sh
$ npm -v
2.15.11
```

### 2. Create a folder and install the `zigbee-shepherd` module
* Refer to [**How to use zigbee shepherd**](https://github.com/zigbeer/zigbee-shepherd/wiki/2.-How-to-use-zigbee-shepherd)
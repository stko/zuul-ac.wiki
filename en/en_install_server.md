# A Zuul Node-Red Ubuntu Server

A complete server setup exeeds the scope of the zuul documentation, so this can be seen as a sample reference guide how to create a complete server.

As this sample is made for a company environment, it contains additional elements like access control and HTTPS connections, which you (hopefully) won't need if you run Zuul in your own home

## Install Ubuntu and additional packages

This sample is made based on ubuntu-20.04-live-server-amd64.iso

It should also work on RaspberryOS (aka Raspian)

Install Ubuntu or RaspberryOS first. Then add some more packages with


`sudo apt install mosquitto npm`


## Install Node-Red

  `sudo npm install -g --unsafe-perm node-red node-red-admin`


With the same command the package can be updated, if needed.


Following https://nodered.org/docs/getting-started/raspberrypi , we execute

  `bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)`


The installer script creates a systemd service, which is executed by the actual user in his homedir

The following commands are provided to work with the service:

* node-red-start - this starts the Node-RED service and displays its log output. Pressing Ctrl-C or closing the window does not stop the service; it keeps running in the background
* node-red-stop - this stops the Node-RED service
* node-red-restart - this stops and restarts the Node-RED service
* node-red-log - this displays the log output of the service


## Autostart on boot

If you want Node-RED to run when the computer is is turned on, or re-booted, you can enable the service to autostart by running the command:

```sudo systemctl enable nodered.service```

To disable the service, run the command:

```sudo systemctl disable nodered.service```

## Generate HTTPS Keys

### Node Red
If the web server shall run on https, we need some key file. These will be generated with

  `openssl req -newkey rsa:2048 -new -nodes -x509 -days 3650 -keyout key.pem -out server.pem && echo "saved as key.pem and server.pem"`


Start and stop node-red to generate it's settings file

Then open the settings file

  `nano .node-red/settings.js`

uncommend the fs section
```
// The `https` setting requires the `fs` module. Uncomment the following
// to make it available:
var fs = require("fs");
```
uncommend the adminAuth section
```
    adminAuth: {
        type: "credentials",
        users: [{
            username: "admin",
            password: "$2a$08$zZWtXTja0fB1pzD4sHCMyOCMYz2Z6dNbM6tl8sJogENOMcxWV9DN.",
            permissions: "*"
        }]
    },

```
adapt the https and requireHttps like this:
```
    https: {
        key: fs.readFileSync('/home/steffen/key.pem'),
        cert: fs.readFileSync('/home/steffen/server.pem')
    },

    // The following property can be used to cause insecure HTTP connections to
    // be redirected to HTTPS.
    requireHttps: true,
```

To calculate your own password hash, use 

`node-red-admin hash-pw`


### Mosquitto 
create a new config file 

`sudo nano /etc/mosquitto/conf.d/zuul.conf`

containing

```
# force login password
password_file /etc/mosquitto/passwd

# add websocket
# actual causes mosquitto to crash at start, so commended out
# listener 9001
# protocol websockets
```



and create a password file

 `mosquitto_passwd -c /etc/mosquitto/passwd zuul`


 ## Install Zuul itself

 git clone https://github.com/stko/zuul-ac.git

(workaround, as the zuul server has a hardcoded key file path): Copy the key file to the server

`cp *.pem zuul-ac/`

Install python packages

`sudo apt install python3-pip`

`sudo pip3 install ecdsa`

Create the systemd zuul service. Do not forget to adapt user name and path to the user name you've used during the OS installation

```
cat << 'EOF' | sudo tee  /etc/systemd/system/zuul.service
[Unit]
Description=Zuul Telegram Bot
Wants=network.target
[Service]
WorkingDirectory=/home/pi/zuul-ac/
ExecStart= /usr/bin/python3 /home/pi/zuul-ac/zuulac.py -s
Restart=always
[Install]
WantedBy=default.target
EOF
```
Enable zuul

`sudo systemctl enable zuul`

Start zuul

`sudo systemctl start zuul`

Configure zuul via [web UI](en_install#uiconfig). After configuration a config file (config.json) can be found in the config subdirectory.

To protect your UI with a password, open that config.json file with a text editor and enter your password in the `current_password` field.

restart zuul with

`sudo systemctl restart zuul` 

to activate your password.

When a password is given, then
* changes through the UI will only be recocnized if the right password is given in the password field
* the Telegram API token will not shown in the UI anymore and can only be edited directly in the config file
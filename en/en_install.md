# How to add Zuul-AC to my house?

Now it becomes technical: Zuul can do both, it either
* works as an Add-On  which can be added to existing Smart-Home systems
* or as a standalone app for simple just-open-the-door operations

It's a python program which communicates via websocket with the smart home application, so it should be compatible with the major open source solutions (OpenHab, NodeRed, FHEM, HomeAssistant, IOBroker etc.) 


# Creation of our own Door- Telegram- Bots

First you'll need of course the Telegram Messenger and an own account. As it's much easier to copy text from inside a browser as on a mobile, it's recommended to use the [web interface of Telegram](https://web.telegram.org) for the installation-

When Telegram is ready to go, you search in the contacts for ```botfather```, the Telegram own bot manager and start a chat with that bot.

With the command  ```/newbot``` the generation of our own bot is started and you'll be asked to answer a few questions.

Do not forget to remember the username you give for your bot to find him again later in Telegram.


At the end the so called ```HTTP API Token``` will be shown. This long character strings is used as the identification when our Zuul program is going to connect to the Telegram service later. So please copy this string out of the chat window and store it on a save place, e.g. in a text file.


Armed with this token, we can now install and configure.


## Installation

Zuul runs either conventional as a collection of python scripts, but it can also be build as a Docker image and started as a container


### As Python - Script

With this command we download all zuul files on our disk:

```
git clone https://github.com/stko/zuul-ac.git
```


Then we change into the new directory and start zuul

```
cd zuul-ac
python3 zuulac.py
```


### As Docker - Image
If you want to install Zuul-AC as docker image, just call

```
docker build -t zuulac  https://github.com/stko/zuul-ac.git
```

Then you can start the image with


```
docker run  --mount source=zuul,target=/config -p 8000:8000  zuulac 
```

If the container should communicate with other containers (which is mostly the case), it has to be assigned to the related network with the  --network parameter

```
docker run  --mount source=zuul,target=/config -p 8000:8000 --network=ct-smart-home_default  zuulac 
```

To let it run in the background, the --detach (or -d) parameter is needed

```
docker run  --mount source=zuul,target=/config -p 8000:8000 --detach --network=ct-smart-home_default  zuulac 
```



or for docker-compose here's the snipplet for the docker-compose.yml:

```
services:
  zuulac:
    image: "zuulac"
    ports:
      - "8000:8000"
    volumes:
      - zuul:/config
    depends_on:
      - nodered
    restart: always

volumes:
  zuul:
```


## <a name="uiconfig"></a>Configuration via web interface

In the default configuration you can reach Zuul by its build-in webserver on http://localhost:8000/ 

There you can, if Zuul runs as normal python script, change the server parameters and restart the program to make the changes active.


If Zuul runs as Docker container, you should **not** change the webserver settings

When you are happy with the server setting, enter your reveiced API token into the field ```Telegram Bot Token```. When saving this, the Bot is started, so you do not have to restart the zuul program.

Now the bot is online and can be searched and found by its  ```Username``` in the den Telegram contacts.

But he does not know his master yet.

When you now start a chat with your bot, you will be shown as "Unknown User (12345678)". Important is the number in brakets, because that's  our **own** telegram internal user id.

Please copy also this number and enter it as Admin ID in the Zuul web configuration windows.

Every user, who is configured as admin, has full 24/7 access to the door and can always share his key

After configuring yourself as admin, you should now get the normal key menu instead of "unknown user" when you write something to the bot.

By that the normal installation and configuration is done. From now on you can manage Zuul through the telegram messenger, lend keys, fetch them back etc..


But to open a real door, you now also need a connection between Zuul-AC and your smart home

## Smart-Home Interface

Zuul communicates with the smart home via websockets, or more precisely it waits for an incoming websocket connection on the server port configured in the configuration.

This data exchange works in both directions, so Zuul not just only ansers requests from the smart home client, it also send requests.

So the smart home must be able to react and to handle incoming requests too.

More details about the data exchange can be found in the [backend description](en_backend)




### NodeRED
For NodeRed there's a complete sample flow in the NodeRed directory

## Standalone Application
In case that there's no need for a smart home integration, Zuul can run also just for its own. There is a [zuul_standalone_example.py](https://github.com/stko/zuul-ac/blob/master/zuul_standalone_example.py), which shows how to create a small program with Zuul as background service.

This sample can be copied as `zuul_standalone.py` and adjusted to the individual needs of the own appication.

### Installation of a raspberry pi with Ansible
As a use case for the a.m. standalone application, there's a supporting [Ansible](www.ansible.com) playbook in the `ansible` folder, which installes a fresh raspberry with a complete zuul-ac setup.

This contains a `zuul_standalone.py` which reads a QRCode from a serial QRcode reader (e.g. GM861) on the UART at GPIO 14/15.

After a successful user authorisation, the GPIO 2 is set to high for three seconds (to activate a door opener).

As a hardware support there's a 3d housing model in the `hardware` folder, where the qrcode-reader and a raspberry zero fits into.

There's also a schematic which gives a sample hardware application to control a door opener. ATTENTION: Please notice that the design ONLY supports AC power supply, but NO DC powered door openers!


After the installation went through, only the individual zuul_standalone.py (made out of zuul_standalone_example.py) need to be copied, if nessecary,  into the `/home/pi/installdir/zuulac` folder. Then after a restart the individual application will start, ready to use.
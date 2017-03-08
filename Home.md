Welcome to the PiDSController wiki!

This controller will allow you to control the openHome java DS player, from the web and link it to IFTTT.

**Support for Linn DS players will be added later.**

Hardware: preferably a Raspberry Pi 3 with a wired ethernet connection
An iPhone of Android device to control the Raspberry Pi
Steps:

### 1. Install Debian light
### 2. Install Particle Firmware for Raspberry Pi
### 3. Create an account at www.particle.io
### 4. Set up the Particle firmware on the Raspberry Pi according to instructions on www.particle.io
### 5. Install the Particle software on your iPhone or Android device. Log in with your Particle account
### 6. Make sure your Particle Raspberry Pi is visible on your phone 
### 7. Open the web IDE on www.particle.io and select your device
### 8. Paste the following software into the IDE

    #include "Particle.h"
    
    int dsOn(String command)
    {
            Process proc = Process::run("curl http://localhost:80/myapp/mediaplayer/setStandbyMode?value=false");
            proc.wait();
            return 0;
    }
    
    int dsOff(String command)
    {
            Process proc = Process::run("curl http://localhost:80/myapp/mediaplayer/setStandbyMode?value=true");
            proc.wait();
            return 0;
    }
    
    // Note there is a 12 character limit on a function name
    
    void setup()
    {
            Particle.function("DSon",dsOn);
            Particle.function("DSoff",dsOff);
            Particle.function("ALLoff",Alloff);
    }
    
    void loop()
    {
            delay(50);
            // Nothing to do here
    }
    
    int Alloff(String command)
    {
            Process proc = Process::run("bash /home/pi/alloff.sh");
            proc.wait();
            return 0;
    }

You can add additional players by simply adding additional functions in the above file. Make sure you understand the rules for programming the Particle Firmware. If your code does not compile, refer to the Particle web site. No support will be given in this Wiki.

###9. ssh into your Raspberry Pi and perform the following steps

Install some software:

    sudo apt-get install gupnp-tools

Run the following application and find the UUID of your DS:

   gssdp-discover

Copy the UUID and use it in the following step instead of <uuid>

Create the following script:

    sudo nano alloff.sh

Paste the following code and save the file:

    #!/bin/bash
    #: Switch off all DS players
    SCRIPTS=/home/pi
    UUID=uuid:<uuid>
    DS=`${SCRIPTS}/discover.sh ${UUID}`
    
    curl -m 4 http://ds.local:80/myapp/mediaplayer/setStandbyMode?value=true

    ${SCRIPTS}/dssleep ${DS}
    
Make the file executable:

    sudo chmod +x alloff.sh

    sudo nano discover.sh

Paste the following and save the file:

    #!/bin/sh
    gssdp-discover -t ${1} -n 3 | grep Location | sed 's/.*http:\/\///' | sed 's/:.....\/.*//'

    sudo chmod +x discover.sh

    sudo nano dssleep

Paste the following text:

    #!/bin/bash
    nc -w 5 192.168.1.100 23 < /home/pi/sleep.txt

    chmod +x dssleep

    sudo nano sleep.txt

Paste the following text and save the file:

    Action Ds/Product 2 SetStandby “1"

Change the name of the player appropriately (from ds.local). It can be a local player or another player on your network.

You can add additional players by adding other "curl" lines.

### 10. Use IFTTT to control your players

Since Particle supports IFTTT, you can now automate the operation of your players. You can use the Life360 Channel to switch off all players when the last member of the family leaves the house. You will never have to worry about leaving your equipment on when you are not at home.

You van also clears an IFTTT Button that will make all players sleep.
 
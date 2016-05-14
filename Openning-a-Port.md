#Openning a Port
**Is a very hassle-free way rather than Port-Forwarding your Router.. :3.**

**You're seconds away to successfuly running your server!**

### By default, we open port 19132.

To do so, enter the command..

>sudo firewall-cmd --zone=public --add-port=19132/udp --permanent 

Then

>sudo firewall-cmd --reload

**There you go! The port 19132 is now open and you're free to run your server! :D Good Luck!**
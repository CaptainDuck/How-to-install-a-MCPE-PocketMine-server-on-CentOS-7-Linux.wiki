#Changing your PocketMine Server to ImagicalMine
**It's pretty easy as you could execute it in few commands.**

>**Pls Note: All commands MUST be entered in your SSH Console.**

>Don't know ImagicalMine? Visit [This Page!](https://imagicalmine.net)

**Okay! Your seconds away to run a ImagicalMine Server!**

**First of all, we need to go to our PocketMine directory..**

To do so, just enter the command..

`cd (PocketMine Directory)`

**Then, we need to replace our PocketMine Phar to ImagicalMine phar**
To do so, just enter the command..

`screen -r`

`stop`

`rm PocketMine-MP.phar`

Then..

`wget http://imagicalcorp.github.io/ImagicalMine/service-download/ImagicalMine.phar`

`mv 'ImagicalMine.phar' PocketMine-MP.phar`

**Then we reload the server to apply the changes..**
To do so, enter the command..

`screen -r`

`reload`

**Then your server is now fully a ImagicalMine one!.**
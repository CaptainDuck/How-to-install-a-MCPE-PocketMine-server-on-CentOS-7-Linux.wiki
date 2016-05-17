#Changing your PocketMine Server to Genisys
**It's pretty easy as you could execute it in few commands.**

>**Pls Note: All commands MUST be entered in your SSH Console.**

>Don't know Genisys? Visit [This Page!](https://github.com/iTXTech/Genisys)

**Okay! Your seconds away to run a Genisys Server!**

**First of all, we need to go to our PocketMine directory..**

To do so, just enter the command..

`cd (PocketMine Directory)`

**Then, we need to replace our PocketMine Phar to Genisys phar**
To do so, just enter the command..

`screen -r`

`stop`

`rm PocketMine-MP.phar`

Then..

`wget https://jenkins.mcper.cn/job/Genisys-master/lastSuccessfulBuild/artifact/artifact/Genisys_1.1dev-382.phar`

`mv 'Genisys_1.1dev-382.phar' PocketMine-MP.phar`

**Then we reload the server to apply the changes..**
To do so, enter the command..

`screen ./start.sh`

`reload`

**Then your server is now fully a Genisys one!.**
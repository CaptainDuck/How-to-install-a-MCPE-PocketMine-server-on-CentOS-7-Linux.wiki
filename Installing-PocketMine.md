#**Installing PocketMine**

>**Please Note: All commands MUST be entered in SSH Console**

**First, we need to install the Dependencies..**

To install, enter the command,

>yum install -y perl gcc g++ gcc-c++ make automake libtool autoconf m4 gcc-multilib screen bison

After it has been installed, we need to create a directory where we should install our PocketMine server..

To do so, enter the command..

>mkdir (name)

After that, we enter to the directory we just created..

To do so, enter the command..

>cd (name)

Now, we install the tools to install our PocketMine server..

To do so.. Enter these commands,
>wget https://raw.githubusercontent.com/PocketMine/php-build-scripts/master/installer.sh

>chmod +x installer.sh

>./installer.sh

If the console says
>This script is running as root, this is discouraged.
It is recommended to run it as a normal user as it doesn't need further permissions.
If you want to run it as root, add the -r flag.

Enter the command..
>./installer.sh -r

Then..

>wget -N https://raw.githubusercontent.com/PocketMine/php-build-scripts/master/compile.sh

>chmod +x compile.sh

>./compile.sh

and Finally..

>wget -N https://raw.githubusercontent.com/PocketMine/PocketMine-MP/master/start.sh

>chmod +x start.sh

**Now we have our necessary tools to run and install our server.**

To start our server enter the command..
>screen ./start.sh

**Note: To prevent running multiple servers in desame port, i recommend to use screens, like the command above, and to go back to your screen/console enter**
>screen -r

**Another Note: To connect to your server and display online status on Minecraft PE, the port (by default) "19132" must be open..**

## To open a Port, visit [This Page](https://github.com/CaptainDuck/How-to-install-a-MCPE-PocketMine-server-on-CentOS-7-Linux/wiki/Openning-a-Port)


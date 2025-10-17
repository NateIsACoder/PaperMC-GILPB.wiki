This is a guide to configuring my code. When you open the file, one of the first things you see is:
```
# CONFIGURATION
MINECRAFT_VERSION="1.21.10"  # This is your MC version
SERVER_DIR="/home/mcserver/Minecraft"  # Change to your server directory
BACKUP_DIR="/home/mcserver/Minecraft/backups"  # Where the program stores backups
JAR_NAME="paper.jar"  # Name of your server jar file
```
I think most of the comments attached describe the configurations pretty well, but just in case, ```MINECRAFT_VERSION``` is just the Minecraft version that your server is running on, ```SERVER_DIR``` is the place where your server folder is located. If your folder for your server is on your desktop, it would be ```/home/desktop/<minecraft_dir_name>```. ```BACKUP_DIR``` is just the place that your backup directory is located. If you have no folder named ```backup_File_directory``` on startup, it will create one in the directory you specified in the ```SERVER_DIR``` so if it wasn't obvious, you need to specify a valid directory name. Finally, the variable ```JAR_NAME``` is just the name of the jar file in your Minecraft file. You can probably leave this one alone. Any questions can be submitted in the issues tab.
For this guide, I have chosen to install Intellij on the docker image. If you choose a different IDE such as eclipse, the steps may differ. Also, I am running WSL2 so users with native Linux may also have steps that differ. 

1. Ensure that you have the latest JRE installed. This is done by running the following commands:
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install default-jre

2. Begin running the docker image on your local machine and open up the environment with your respective VNC viewer.

3. Open the browser and download your choice of IDE. In my case, I downloaded Intellij. You could also download the IDE through the command line, which I did running the commands:
$ wget https://download.jetbrains.com/idea/ideaIC-2021.1.3.tar.gz

Then unzip the file using:
$ tar -zxf <file name> 
(In my case tar -zxf ideaIU-2021.1.3.tar.gz)

4. Change the directory in the terminal to where the running script is. For Intellij, the running script is located in the Idea-IC-.ver_num/bin
$ cd idea-IC-2021.1.3/bin

5. Run the launcher. For intellij the command is:
./idea.sh
# Cockpit was the name of the application to take remote control of linux Rocky with a external Web browser
1. log into the server interface and strate a command line
2. sudo dnf install cockpit 
> sudo (superuser do) run the next command with administrator's provilége  
> dnf (Dandified YUM) is the package manager for Rocky linux. this is the program that permit to install other program  
> install is the dnf's command to install a new program  
> cockpit is the name of the program to manage Rocky Linux 
3. sudo systemctl start cockpit.socket
> Start the cockpit program
4. sudo systemctl status cockpit.socket
> display stat of cockpit
5. sudo systemctl enable cockpit.socket
> enable automatc start of cockpit on reboot
6. sudo firewall-cmd --permanent --zone=public --add-service=cockpit
> modify firewall port's parameters for open cockpit access
7. sudo firewall-cmd --reload
> reload firewall configuration to apply modification
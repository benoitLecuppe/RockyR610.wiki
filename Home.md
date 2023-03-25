Welcome to the Rocky linux 9.1 on DELL R610 PERC/6 wiki!

# Install#
I work on windows 11 / chrome

1. I download Rocky linux 9.1 from https://rockylinux.org/.
>I use BOOT version (Démarrage en Français) for X8_64.  
> the file Rocky-9.1-x86_64-boot.iso was put in my dowloads directory by chrome
2. I download PERC/6 driver from ElRepo.org https://elrepo.org/linux/dud/el8/x86_64/
>the driver file is [dd-megaraid_sas-07.719.03.00-2.el9_1.elrepo.iso](https://elrepo.org/linux/dud/el9/x86_64/dd-megaraid_sas-07.719.03.00-2.el9_1.elrepo.iso)	2022-12-06 18:55	686K  
>verify that version (here el9_1) corresponding to the version of Rocky Linux (here 9.1) 
3. use RUFUS to burn Rocky-9.1-x86_64-boot.iso as bootabable USB KEY https://rufus.ie/fr/
4. Format a second USB Key 
>Set OEMDRV as volume label in format tool
4. Copy the iso driver file on the OEMDRV USB key
> don't try to burn the iso file, jut copy it on a wheel formated USB key
5. n BIOS of R610, find boot's disc order option and set it for server will boot on usb disk first
6. Plug Rocky Linux USB key in Front USB Port and OEMDRV in rear USB port
7. Reboot Server and wait Rocky Linux installation begin
> Normaly linux installer autodetect the driver usb key named OEMDRV.  
> the perc raid disk must be appare in the list of disks



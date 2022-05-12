To get a more current version of BossOS, self-compilation may be necessary. To do so, the package "archiso" is necessary, and must be on a system running base Arch. Archiso-git is on the AUR for other Arch-based distros, but dependancies are not always on the repos. This makes it impossible to compile on systems running Manjaro, potentially other OS's.

To Compile:  
`sudo pacman -S archiso`  
`mkdir bosswork`  
`git clone https://github.com/Chicken-in-a-Can/BossOS && cd BossOS`  
`cp -r Installer OS/airootfs/root`  
`cp -r Configs OS/airootfs/root`  
`cp "Custom Software"/BossPhone/bossphone OS/airootfs/root && cp "Custom Software"/BossPhone/.cred OS/airootfs/root`  
`cd ..`  
`sudo mkarchiso -w bosswork -o ~/ -v BossOS/OS`  

This will compile BossOS and place the ISO into your home directory. This ISO may be less stable than any official release. Some features may be unfinished.

## Important:
If at any point the compilation fails **DO NOT** just delete the files, this can cause damage to your system. First you must run   
`findmnt` and find if the folder is mounted, if it is, unmount it and then you can delete the files.
More information can be found on the [arch linux wiki](https://wiki.archlinux.org/title/Archiso#Removal_of_work_directory)  
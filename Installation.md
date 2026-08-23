wifi-man is currently just a bash script, so it can just be downloaded and made executable. This makes it portable, and is the whole goal of the project, easily usable, and portable.

--------------------------------------------------------------------------------------------------------------

### Installation Steps:                                                                                                                                     
Note:   These commands are run from the terminal
- Download:                                                                                                                                                    
You can download 2 wifi-man variants, the script, or compiled executable.                                                                    
Script download: `wget https://github.com/chiefbigrubberduck/wifi-man/raw/main/wifi-man`                                                                     
Exec download: `wget https://github.com/chiefbigrubberduck/wifi-man/raw/main/wifi-man.exec`                                                                       
Note: wget will have to be installed                                                                                                                    
- Make executable: `sudo chmod +x wifi-man` 
- Run: `./wifi-man(.exec if chosen)`
- Note: The script or executable can always be renamed and run with that new name!                                                                    

Note: This has not "installed" anything there is merely a script in whatever directory you ran the wget command, that can be executed.           
If you want to make it executable across your entire system, regardless of where it is, you can use [Pathadder](https://github.com/chiefbigrubberduck/Linux-Utils/wiki/Pathadder). This automatically adds wifi-man to your system $PATH.
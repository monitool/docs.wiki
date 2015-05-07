Automatic client is console application giving information about ten computers with the biggest load of CPU, RAM memory or hard disk in multiple Monitor networks. Prerequisite for running the program is configuration file which contains data about URL of Monitor application(s) and access data for it. To run application user has to execute command `java -jar monitool.jar`. By default application shows top ten computers with the biggest memory load but with use of specified parameter it can show data ordered by CPU load or disk load. Example: command `java -jar monitool.jar c` gives information ordered by CPU load, analogously for memory load parameter is `m` and for disk load `d`.  
Application continuously refreshes data and detects changes in sensors list - new sensors registered to Monitor are added and sensors which stop sending data are omitted.

Example of configuration file:
>\<?xml version="1.0"?>
>\<monitors>
>	\<monitor>
>		\<url>http://monitool.herokuapp.com:80/api/</url>
>		\<email>autoclient@monitool.com</email>
>		\<password>autoclient</password>
>	\</monitor>
>\</monitors>
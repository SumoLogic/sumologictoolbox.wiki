![Monitors Tab Image](https://github.com/SumoLogic/sumologictoolbox/blob/master/screenshots/monitors_tab.png)

***
The monitors tab is used to view/backup/restore/copy/delete monitors/monitor folders.  

Include Connections Option: When copying a monitor this option (on by default) will cause any connections used by that monitor to be replicated to the target org. If this is unchecked then the connection dependency will be removed from the monitor during the copy. This may result in a monitor with no configured alert methods. 
***
When copying to the special FILESYSTEM: region the resulting file will always contain any connections associated with exported monitor(s). The "Include Connection" option will be applied when copying the file TO a Sumo Logic org.
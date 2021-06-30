![Collector Tab Image](https://github.com/SumoLogic/sumologictoolbox/blob/master/screenshots/collector_tab.png)

***

The Collector tab allows you to view/delete collectors and copy/view/delete sources between collectors. 

The most common use case for this tab is copying sources from 1 installed collector to 1 or more other installed collectors in the SAME ORG. This allows one to rapidly configure multiple servers that require the same set of sources. To do this you must:

1. Select the same org on the left and right sides.
2. Select the source collector on one side.
3. Select 1 or more sources from that collector (use shift-click or ctrl-click to select multiple sources).
4. Select the target collector(s) on the other side (use shift-click or ctrl-click to select multiple target collectors).
5. Perform the copy. 

**Note**: Unlike most other tabs the copy operation here is not multi-threaded. This means that the UI will "freeze" during long copy operations. Hopefully this will be fixed in the future. 

You can use this tab to copy installed collector sources between orgs as well but it's not a common requirement. 
Your mileage will vary when attempting to copy hosted sources between orgs as many of them will not work or fail to copy altogether due to API limitations. 

**Note**: Be careful when copying any source that contains passwords/keys. For example a remote Windows Event source contains a password. The API exports this source with the password field redacted. This means that when copying to another collector the copy will succeed but the source will not work until you enter the Sumo Logic UI and re-enter the password. 


***

When using the special FILESYSTEM: region the folders will appear in the collector list and the files will appear in the source list.
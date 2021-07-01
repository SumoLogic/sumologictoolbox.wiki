![Scheduled Views Tab Image](https://github.com/SumoLogic/sumologictoolbox/blob/master/screenshots/scheduled_views_tab.png)

***

The scheduled views tab is used to view/backup/restore/copy/delete Sumo Logic scheduled views between orgs. 

**Use Current Date Option**: Scheduled views can be configured to retroactively aggregate data. The "use current date" option (checked by default) indicates that no retroactive processing should take place. The current time and date will be used to indicate the start date for view procession. If you uncheck this option the the start date from the source will be used. There is currently no way to set this to a custom value in SumoToolBox. You must use the Sumo Logic UI or a custom API script to set a custom start date. 


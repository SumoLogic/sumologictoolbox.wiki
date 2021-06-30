![Custom Insights Image](https://github.com/SumoLogic/sumologictoolbox/blob/master/screenshots/custom_insight_tab.png)
***
The custom insight tab allows you to view/backup/restore/copy/delete custom insight between Sumo Logic instance which have the Cloud SIEM Enterprise feature enabled. 

For the custom insights tab to function you **must**:
1. Have the Cloud SIEM Enterprise module enabled for your account
2. Have an account with a unified API. 

When copying custom insights between orgs any custom rules used by the custom insights will also be copied. 

***
When copying to the special FILESYSTEM: region the resulting file will always contain any custom rules associated with the custom insight. 


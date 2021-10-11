![Package Editor Image](https://github.com/SumoLogic/sumologictoolbox/blob/master/screenshots/package_editor.png)

***
The package editor is used to create packages from Sumo Logic config items such as users, roles, dashboards, searches, saved searches, lookup tables, partitions, scheduled views, field extraction rules, connections, monitors, rules, custom insights, mappings, SAML configuration, etc...

In the initial release (0.11) these must already have been copied to the local filesystem as JSON files using the various tabs in the SumoToolBox UI. Future releases will support copying config straight from the org into the package. 

Some item types include additional options:
* Content (dashboards, searches, etc.) for instance includes options to share the content with the whole org (read only) and with the administrator role (read/write.) Also you can choose to include webhook connections for scheduled searches. 
* Users include an option to deploy any roles they may have been in in the org they were copied from. This option is off by default.
* Monitors include an option to deploy any connections the monitor relies on. 

Note: Content items such as dashboards and searches are deployed from packages to "Admin Recommended" in the library. 



![Credential Store Image](https://github.com/SumoLogic/sumologictoolbox/blob/master/screenshots/credential_store.png)

***

The top portion of the SumoToolBox UI is where you enter and optionally store credentials for the various SumoLogic accounts that you will be managing. This is further subdivided into left and right areas. Being able to specify creds for two different orgs simultaneously (left and right) allows the moving of configuration between these orgs, though some tabs only use the left credentials. 

It is possible to use most SumoToolBox features by selecting your SumoLogic deployment from the "region" drop down and entering your API key information temporarily, however you can also save you information in an encrypted credential store on your local hard drive. To do so you must first create an encrypted credential store by clicking the "Create Cred Database" button in the top middle of the screen. This will ask you to select a master password and then the cred store will be enabled. If you exit the SumoToolBox utility you will need to click "Load Cred Database" and re-enter your master password to get access to your saved credentials. 

**Do not lose your master password. There is no way to recover it.**

If you would like to remove your credential database permanently you can do so with the "Delete Credential Database" button. 


***


Once you are authenticated into your credential database you can begin saving credentials into it. This is done with the "Create Preset", "Update Preset", and "Delete Preset" buttons. 

Once you've tested a set of credentials you can save them to the database with the "Create Preset" button. This will ask you to type in a preset name to access them by.
If you need to update the region, ID, or Key you can make your changes and click the "Update Preset" button. 
The "Delete Preset" button will remove the preset from the database completely. 

Use the "Preset" dropdown menu to switch between saved sets of credentials. 


***

# Special Regions

The region dropdown contains a list of Sumo Logic deployments. Your Sumo Logic org is hosted in one of these regions and you must choose the 
correct one to use this tool. There are potentially other regions in the dropdown that don't correspond to your Sumo Logic account. They are as follows:

* FILESYSTEM: - This special region points to your local hard drive(s). Choosing this region allows you to select a folder and "Copy" a backup of the item to you local drive. Alternatively you can "Copy" from the filesystem to Sumo Logic as well. 

![Partitions Tab Image](https://github.com/SumoLogic/sumologictoolbox/blob/master/screenshots/partitions_tab.png)

***
The partition tab is used to view/backup/restore/copy/delete Sumo Logic partition configs between orgs.

**NOTE**: Copying a partition config will create the same partition in the destination org but **WILL NOT** copy the data in that partition. Copying data between orgs is not possible in this way. 

Note that even though there is a "delete" button partitions are never deleted, only decommissioned. This tab will only show active partitions so it may appear that the decommissioned partitions are deleted but they still exist in a decommissioned state. **These decommissioned partitions count against the 50 partition limit** per organization so plan carefully when creating partitions. 
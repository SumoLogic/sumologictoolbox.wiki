![User Tab Image](https://github.com/SumoLogic/sumologictoolbox/blob/master/screenshots/users_tab.png)

***
The users tab is used to view/backup/restore/copy/delete users.

Include Roles Option: When copying a user this option (on by default) will cause any roles that user is a member of to be replicated to the target org. If this is unchecked then the only role memberships that are carried over will be analyst and administrator (if applicable.) If the option is unchecked and the user is no in the analyst or admin roles then the user will be copied and added to the analyst role. 

When copying to the special FILESYSTEM: region the resulting file will always contain any roles associated with exported user(s). The "Include Role" option will be applied when copying the file TO a Sumo Logic org.
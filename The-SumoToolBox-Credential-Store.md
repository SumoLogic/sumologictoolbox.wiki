![Credential Store Image](https://github.com/SumoLogic/sumologictoolbox/blob/master/screenshots/credential_store.png)

***

The top portion of the SumoToolBox UI is where you enter and optionally store credentials for the various accounts that you will be managing. This is further subdivided into left and right areas. Being able to specify creds for two different orgs simultaneously (left and right) allows the moving of configuration between these orgs, though some tabs only use the left credentials. 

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


### Credential Encryption Details:
    
    1. Argon2 for main password hashing
    2. AES 256 (GCM) for encrypt/decrypt of credentials
    3. PBKDF2HMAC using SHA3_512 to create 256 bit encryption/decryption keys 
       (500,000 iterations using a 64 byte random salt)
    4. salts are generated randomly per set of credentials every time they are saved/updated in the database

### Credential DB FAQ:

    Q: I see a flaw in your implementation. Can I send feedback?
    A: Please do! I have done my utmost to do this in the most secure fashion possible but any constructive 
       feedback is welcome! Please read the rest of the FAQ first though before sending feedback.
       You can send feedback to: tmacdonald@sumologic.com

    Q: What is Argon2? I've never heard of it!
    A: At the time of writing argon2 was the recommended password hashing algoritm by the password hashing 
       competititon.
       https://password-hashing.net/ 

    Q: I have my own keystore, can I use that instead?
    A: Yes! I have attempted to write sumologictoolbox in such a way that you can implement your own version
       of the CredentialDB class that calls or implements a different keystore. To this end I have done the
       following:

       1. Sumologictoolbox will pass a username/id as well as a password to the CredentialDB class if one is
          set in the sumologictoolbox ini file.
       2. You can turn off the "create/delete cred database" button in sumologictoolbox with the appropriate
          setting in the sumologictoolbox ini file. This will leave only the load button to be used in 
          connecting to the external credential store.
       3. Sumologictoolbox will only activate the "create preset", 'update preset', and 'delete preset' 
          buttons if the "add_cred", "update_cred", and "delete_cred" methods exist in the CredentialDB class. 
          This means you can implement a read-only version of this class that authenticates against an 
          external credential store. I've added comments to each method marking them as "required", "optional",
          and "internal". You only need to implement the "required" methods for a read-only credential store.

    Q: I looked at your code. Why are you storing the salt in the open? Doesn't that make it worthless?
    A: The salt is stored in "plain text" with the encrypted data as they must be used for decryption. 
       This is an accepted practice. For more information on why that is the case I suggest the following 
       reading:
       https://crackstation.net/hashing-security.htm
    
    Q: Can I turn all of this off? I don't want my users using your/any credential store.
    A: Yes! You can turn it off in the Sumologictoolbox ini file.
    
        

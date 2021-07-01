![Source Update Tab Image](https://github.com/SumoLogic/sumologictoolbox/blob/master/screenshots/source_update_tab.png)

***

The source update tab is used to modify a set of data sources at one time. This can be handy when one is face with tens, hundreds, or even thousands of sources that need to be modded. The types of modifications that can be made are:

1. Add a new processing rule to each source (exclude message, include message, hash, mask)
2. Remove a processing rule from each source
3. Modify the source category for the source

Step 1: press the "Refresh Sources" button. This will begin getting a list of every source, source category, and source field in the org. This is multi-threaded but can still take quite some time for an org with many collectors. 

The resulting list in the left pane is color coded:

     Pink - Source Fields
     Blue - Source Category
     White - Individual source (with collector name in square brackets)

Step 2: Add any of the above to target list.

     * Adding a field will target all sources with that field tag and value
     * Adding a source category will target all collectors with that source category. 
     * Adding a source will target that individual source

Note: It's fine if you mix and match targets and it's also ok if that might result in the same source being targeted multiple times. SumoToolBox will only modify each source once. 

Step 3: Choose an update mode

     * Relative will only add/remove the specified rules
     * Absolute will wipe all processing rules from the target and replace them with those specified

Step 4: Define what updates you wish to perform.

     * Changing the source category will change to source category for the source but it will not retroactively 
       change the source category on already ingested data. Be careful here as changing source categories will 
       mean that you will need to modify any existing dashboards/searches/monitors/mappings to account for the
       change. 
     * Adding rules allows you to specify one or more processing rules to add to the targets
     * Removing rules will present a list of rules present on any targeted sources. You may remove as many rules
       as you like. You can only specify rules to removed in relative mode. Absolute mode removes all rules by 
       default. 

Step 5: Review your changes. Twice. No, three times!

     This tab can save you massive amounts of time but it also has the potential to do serious damage. Be sure of the changes you wish to make. Get a second opinion first. Especially when changing source categories. 

Step 6: Apply Changes. This may be quick or it may take a while. This will also cause the source list to auto refresh when finished, so that might take even longer. 

Step 7: (Options) Oh crap what have I done!!!! Click "Undo"

     The "undo" button should put everything back in the event of catastrophe but it's no reason to get lazy. Stay sharp! 

**NOTE**: The undo buffer is stored in RAM, not on disk. If you exit the program it's gone. You have been warned. 


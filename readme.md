# Summary

This is a sync-enabled Firefox extension. Custom Style Manager allows domain-level CSS styling for any website you visit. Your changes will sync across all of your logged-in Firefox browsers. 

# Description
Currently, Custom Style Manager allows you to make styling changes to the active domain through the editor available in the Firefox Toolbar. Your changes will be synced across all compatible logged in Firefox browsers.

I made this add-on primarily because I wanted the ability to easily and permanently change the look and feel of websites whenever I might want to. If you have some CSS literacy and occasionally feel the same, I hope you will find it useful.

CSM is fully open source; if you are the kind of person who might find some use in it, then you might be the kind of person to improve it at https://github.com/HalilCan/customStyleManager.

The add-on is currently experimental given some bugs.

---

## Back up your rules

Choose **Download backup of all saved rules** in the toolbar popup to save
`custom-style-manager-backup.json`. Apply any pending edits first. The file
includes all saved hostnames, so keep it private.

Each hostname maps to an object with `content` (CSS selectors and declarations)
and `information` (the saved author, creation date, update date and votes).
The popup reports skipped entries if a saved record cannot be read. Creating
a backup leaves your synced rules unchanged.

## Email

custom_style_manager@outlook.com 

## Website

https://github.com/HalilCan/customStyleManager


### Tags
 	css, visuals, web-dev 

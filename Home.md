# Uplus WSS static pages

## List of changes

5/8/2019 
* added ability to pass 'username' or 'pega_userid' as url parameter to the index page - this will automatically login the user and go to the account page.
* fixed couple of issues with the commercial bank account page related to loading the todo list


5/6/2019 
* each user can be assigned an accountID and a contactID - these 2 parameters are passed to each Mashup automatically
* added parameters for cobrowse url and token
* updated PegaHelper.js to use the latest code - removed the included version of Jquery - added support for ProActive chat

5/3/2019 
* added support for extra parameters for each Mashup - the list of extra param is a comma separated list - for example param1=value1,param2=value2  - the extra parameter can be specified for each mashup configuration.
* added allow="geolocation" to the inner iframe - per https://sites.google.com/a/chromium.org/dev/Home/chromium-security/deprecating-permissions-in-cross-origin-iframes
* added ability to hide the recent activities (see setting under the 'ToDo' tab) 
* added ability to hide the bill pay (see setting under the 'Bill Pay' tab) 

## Known limitations
* Support for Pega Marketing recommendation is not yet implemented
* Ability to open a full mashup from the todo list of issues not supported


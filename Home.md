# Uplus WSS static pages

## List of changes

5/16/2019
* Updated the cash projections chart and the account table for commercial bank to be more aligned to the design
* Added support for Knowledge Management - a need tab to set up the Mashup settings is present under the settings page - when configured, a "help" link will be displayed when logged in in the header
* Updated the realtimecontainerscript JS to be in sync with Pega 8.3 - the updated version provide support for 'placement'. Updated the settings page and remove the MaxNumber of offers and instead replaced it by the placement and the click action. On click you can either do a top level navigation to open the offer (TopURL), open the url in a new browser tab or open it in a Mashup. Note that to get it work in a Mashup you need to make sure that the system is using https and is correctly configured for CORS.
* Updated the offer page to also display the offers from the Pega Marketing- Added a new container type called "offer Page" under the settings page
* Previous URL is now passed to the offer request - the previous url will use your objcase name for quicklinks or the offer name for an offer. it is set to index.html for the home page and account.html for the account page.
* Few cosmetic improvements requested by the design team.


5/15/2019
* Updated health for payer with new images and text
* Added support for Pega Marketing offer - the ClickThrough url is now used when clicking on the 'learn more' link. The ClickThrough url will retrieve the offer url from the Pega Marketing system. Because the main doc url needs to stay the same, the clickthrough url is run inside an iframe.

5/14/2019
* Added 2 new parameters under user settings: SubscriberID and extra params - the SubscriberID will be passed to Pega Marketing to get the offer - this avoid the issue where the accountID was used for both subscriberID and mashup parameter. the Extra params allows to add extra parameters related to this user that will be passed to any Mashup case.
* Fix bug in user settings page where the username field was losing focus every time a character was typed
* Updated manufacturing language files and secondary details picture - moved the secondary details picture into each industry instead of being shared for all apps.
 
5/13/2019
* Force a reload of PegaChat during login and logout - when logged in - the ContactId, AccountID and username will now be sent to Pega Chat - on logout, these parameters are cleared.

5/10/2019
* Updated all the translations and images for Comms and Insurance
* Fix iframe width for the Pega Chat modal on a mobile to be only 300px. Height is left unchanged (should be fine on most mobile devices)
* Added keyrates widget for commercial bank

5/9/2019 
* renamed health consumer as health payer
* add support for offers through Pega Marketing - provide url and port number under settings - note that the Pega Marketing instance must run on https. For the account offer, the subcriberID is can be set under the user settings page and is passed to the API. Offer name for each page can be changed in settings - home page for phone also supports offer
* provide ability to support Pega Chat through phone
* improve upgrade logic for old config files so that the system is fully functional after upgrading an old file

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
* Ability to open a full mashup from the todo list of issues not supported
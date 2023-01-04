Uplus allows to render cases and the worklist using the DX API (v1 and v2) using the mashup web component

![image](https://user-images.githubusercontent.com/29442140/210561985-2fda1cf5-0903-46f9-a0ea-c4a9802786b3.png)

* v1 should use basic auth - this is how the 'api' service package is configured by default - there should not be any need to change this
* v2 should use oauth - this is how the 'application' service package is configured by default 

Here are some tips on how to get started:
1/ never change the authentication scheme of the 'application' service package
    leave it as oauth2 - do not switch it to basic auth

2/ always login with the application url

If you want to test the DX api v2, you need to switch your application to Cosmos React, click on button 'generate routing table', generate a new web channel and rebuild the views - first test with the Cosmos React portal to make sure that your app is fully functional

3/ create a new oauth2 client registration
- set a public
- enable password credentials - client credentials is not recommended since it hardcodes the user 
- get the clientsecret before saving the record

4/ change the csrf dynamic settings as indicated in red
especially samesitecookieattributevalue to 'None' and validreferers to a comma separated list of valid referers
![image](https://user-images.githubusercontent.com/29442140/125352731-a409b600-e32f-11eb-9a60-b215057d9df1.png)

5/ in the mashup web demo page [Mashup web component demo](https://pegasystems.github.io/mashup-webcomponent/), enter all settings

![image](https://user-images.githubusercontent.com/29442140/125351390-0792e400-e32e-11eb-9c61-366889ab1d65.png)

you should be able to see the worklist and create case. 

Important Note: Make sure that your system has h**ttps enabled with a valid certificate**. If your system has an invalid https certificate - this will be blocked by Chrome. On Safari or Firefox, go to the url and accept the risk to see the login page, then open a new tab to use the mashup web component. For Chrome, you will need to start the application with the flag --ignore-certificate-errors

6/ When the mashup web component demo is working, do to the uplus application and change the settings -> General

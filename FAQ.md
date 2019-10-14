- Uplus is not working with Chrome - images are very large

this is because Uplus is using rem for all the different settings and it uses a minimum font-size of 1px. At one point, Chrome is defaulting to a minimum font-size of 6px - to change it go to Settings - click on 'customize font' and make sure that the 'minimum font size' is set to the minimum (tiny)

[[https://github.com/pegasystems/uplus-wss/blob/master/wiki/FAQ-Chrome-FontSize.png|alt=FAQ Chrome minimum font size]]

- How to get personalized offers when unauthenticated

Pega Marketing relies on cookies to track unauthenticated users navigating inside the Application. In order to get different offers when browsing the site, the Pega Marketing application and the Uplus application must be on the same hostname. As such you need to deploy the Uplus application inside the same application server as the Pega Marketing system. You can follow these instructions for [more details](https://github.com/pegasystems/uplus-wss/wiki/How-to-customize-the-Uplus-application)

- Browser location inside a Mashup is not working

Chrome browser are now adding feature policy that requires inner iframe to be allowed to query the browser user location - see [https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Feature-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Feature-Policy). Unfortunately the github hosted site does not allow to tweak the header setting to set the feature policy. If you need to support browser location inside a mashup you can use one of the following options:
- use a browser that does not enforce feature policy
- deploy the Uplus application on the same host as the Pega platform used for the Mashup
- deploy the Uplus application on a hosting facility that allows to set the feature policy inside the header
- use the following hosted application on firebase - [https://pegawss.firebaseapp.com](https://pegawss.firebaseapp.com)

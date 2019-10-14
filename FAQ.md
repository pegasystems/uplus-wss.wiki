- Uplus is not working with Chrome - images are very large

this is because Uplus is using rem for all the different settings and it uses a minimum font-size of 1px. At one point, Chrome is defaulting to a minimum font-size of 6px - to change it go to Settings - click on 'customize font' and make sure that the 'minimum font size' is set to the minimum (tiny)

[[https://github.com/pegasystems/uplus-wss/blob/master/wiki/FAQ-Chrome-FontSize.png|alt=FAQ Chrome minimum font size]]

- How to get personalized offers when unauthenticated

Pega Marketing relies on cookies to track unauthenticated users navigating inside the Application. In order to get different offers when browsing the site, the Pega Marketing application and the Uplus application must be on the same hostname. As such you need to deploy the Uplus application inside the same application server as the Pega Marketing system. You can follow these instructions for [more details](https://github.com/pegasystems/uplus-wss/wiki/How-to-customize-the-Uplus-application)

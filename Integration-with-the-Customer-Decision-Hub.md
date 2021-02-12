The Uplus WSS application showcases how to integrate with the Customer Decision Hub platform to display real-time offers and send real-time streaming event to the system to track user interaction.

The CDH provides API endpoints to get the offers from realtime containers. To get more details on real-time containers, the following training and documents are recommended:
* https://academy.pega.com/topic/real-time-containers/v1
* https://community.pega.com/knowledgebase/articles/pega-customer-decision-hub-user-guide/85/triggering-real-time-container-container-rest-service

To configure the CDH, go to the settings page and select 'Customer Decision Hub'. Enter the URL and port of the CDH node.
![image](https://user-images.githubusercontent.com/29442140/107713940-4f87df00-6c9a-11eb-8090-483fccd3e269.png)

Note: the port number is optional - If the Uplus app is running from a separate domain (like github), it is required to run the CDH with https and to have a valid certificate otherwise the browser security will prevent the cross-domain HTTP request.

In the CDH node, make sure the web treatments are associated with the offers. Also make sure the placement type is configured to either Hero/Tile in the treatment.

## Display real-time offers


Offers are shown in 4 different places inside the application:
* home page on desktop
* home page on mobile
* account page
* offer page

The home page on desktop supports one hero placement and several tile placement offers.
[[https://github.com/pegasystems/uplus-wss/blob/master/wiki/PegaMkt-screen6.png|alt=home page offer on desktop]]
 
On mobile, the home page only supports one offer (tile)
[[https://github.com/pegasystems/uplus-wss/blob/master/wiki/PegaMkt-screen5.png|alt=home page offer on mobile]]

Inside the account page, you can have one main offer
[[https://github.com/pegasystems/uplus-wss/blob/master/wiki/PegaMkt-screen3.png|alt=offer in the account page]]

In the offer page ([example of offer page](https://pegasystems.github.io/uplus-wss/retail_bank/offer.html)),
you can have several tile placement offers.
[[https://github.com/pegasystems/uplus-wss/blob/master/wiki/PegaMkt-screen4.png|alt=offer in the offer page]]

Each place has its own configuration settings where you can configure the following details when you provide the container name, the different placements that can be used and the action to perform when clicking on the offer.
[[https://github.com/pegasystems/uplus-wss/blob/master/wiki/PegaMkt-screen1.png|alt=configuration offer]]

If the placement comes back as empty for the offer, it will be automatically added to the page. If the placement  property is not empty, it must matched the filter entered in the 'Placement' input field. For example, if you only want to show 2 offers of type Tile, you will need to enter the value 'Tile,Tile'

Only the home page on desktop supports the Hero placement.

The action dropdown supports the following options:
- Mashup => The offer will open the clickThrough url inside an iframe - this setup is usually used to render the offer inside a Pega Mashup
- PopUp => The offer will be opened as a new browser tab using the clickThroughURL parameter
- TopURL => The offer will be opened in the same document using the clickThroughURL parameter

## Using RTS events

There is no endpoint provided OTB in the Customer Decision Hub that supports these RTS events - you can add a REST endpoint called DigitalActivityStream under the PegaMKTContainer service package.

Currently only FS retail instance has these rules by default.

To tweak the functionality if you have your own endpoint, you can edit the JS file called 'realtimecontainer.js' present under the js folder and modify the function sendRTSEvent. This function will receive the customerID and the item object which has a category and a name.

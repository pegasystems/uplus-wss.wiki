The Uplus WSS app showcases how to integrate with the Pega Marketing application to display real-time offers and send real-time streaming event to the system to track user interaction.

## Display real-time offers

Offers are shown in 4 different places inside the application:
* home page on desktop
* home page on mobile
* account page
* offer page

[[https://github.com/pegasystems/uplus-wss/blob/master/public/img/docs/PegaMkt-screen6.png|alt=octocat]]

The home page on desktop supports one hero placement and several tile placement offers. 
![home page offer on desktop](https://pegasystems.github.io/uplus-wss/img/docs/PegaMkt-screen6.png)

On mobile, the home page only support one offer (tile)
![home page offer on desktop](https://pegasystems.github.io/uplus-wss/img/docs/PegaMkt-screen5.png)

Inside the account page, you can have one main offer
![home page offer on desktop](https://pegasystems.github.io/uplus-wss/img/docs/PegaMkt-screen3.png)

In the offer page ([example of offer page](https://pegasystems.github.io/uplus-wss/retail_bank/offer.html)),
you can have several tile placement offers.
![home page offer on desktop](https://pegasystems.github.io/uplus-wss/img/docs/PegaMkt-screen4.png)

Each place has its own configuration settings where you can configure the following details when you provide the container name, the different placements that can be used and the action to perform when clicking on the offer.
![home page offer on desktop](https://pegasystems.github.io/uplus-wss/img/docs/PegaMkt-screen1.png)

If the placement comes back as empty for the offer, it will be automatically added to the page. If the placement  property is not empty, it must match the filter entered in the 'Placement' input field. For example, if you only want to show 2 offers of type Tile, you will need to enter the value 'Tile,Tile'

Only the home page on desktop supports the Hero placement.

The action dropdown supports the following options:
- Mashup => The offer will open the clickThrough url inside an iframe - this setup is usually used to render the offer inside a Pega Mashup
- PopUp => The offer will be opened as a new browser tab using the clickThroughURL
- TopURL => The offer will be opened in the same document using the clickThroughURL
The Uplus application supports two types of chat implementation:
- Chat using the Pega Digital Messaging platform - this configuration is supported in 8.5 and higher - This is the default and recommended configuration
- Chat using Pega Web Mashup - this configuration is no longer supported and documented

## Chat using the Digital Messaging platform

Once you configure your Chat channel, go to the installation tab to retrieve the code snippet to include in your application
![image](https://user-images.githubusercontent.com/29442140/110507014-a03dfc80-80cd-11eb-9e53-47fa24dee4ae.png)

Retrieve the ID and url and insert these values into the settings page
![image](https://user-images.githubusercontent.com/29442140/110506959-974d2b00-80cd-11eb-81f5-209d30f35544.png)

The Digital Messaging server allows to pass additional tags to the context data - see  https://community.pega.com/knowledgebase/articles/pega-customer-service-implementation-guide/86/context-data-web-messaging

![image](https://user-images.githubusercontent.com/29442140/121287884-6e952700-c8b0-11eb-8d34-68f5380eed86.png)

in order to pass these tags to the DMM, looks for the textarea under the Users tab of the Settings page. The tags are passed as a comma-separated list of tag=value,tag1=value1. When the chat is initialized, the PegaChatTags object will be set with those settings 

![image](https://user-images.githubusercontent.com/29442140/121288073-c764bf80-c8b0-11eb-8b1a-4053a3710a54.png)

## Using Custom Conversation Events
Custom events allows a user to listen for events that are received from the chat widget and take action on the event in their website. Custom events can be used to navigate a user to specific pages or anchors, launch the login modal, or highlight elements within a page.
 
1. To implement a custom event, first open a conversation flow in Pega. On the canvas, add a new ‘Custom Event’ shape.
![image](https://github.com/pegasystems/uplus-wss/assets/29442140/d08e70ae-4a28-474a-8382-4ed70143cb91)

2. Click on the event to configure the details:
![image](https://github.com/pegasystems/uplus-wss/assets/29442140/6472eab9-9de1-41df-9d15-f1e39c7d18c3)

3. On the U+ Website, go to **Settings > Messaging and Co-Browse** and navigate to the custom events section. Edit an existing event or add a new event and fill in the following information:
- **Event Name**: The name of the event defined in the custom event shape in pega
- **Event Action**: The action to take on the website when the event is received. ‘**Click element**’ will click on the page element. ‘**Highlight Element**’ will add a highlight animation to the element
- **Element to select**: The text contained in the element you’d Event action to occur on. E.g. ‘Log in’ or ‘Checking & Savings’
- **Send Event Acknowledgement**: If ‘wait for response’ is configured on the event conversation shape, an event acknowledgement will need to be sent after the event is received to proceed with the conversation. Additional, when this option is selected you’ll need to select when the acknowledgement is sent (e.g. after login success)
![image](https://github.com/pegasystems/uplus-wss/assets/29442140/ca2a8370-9e21-42dc-a032-7f4a7c1eb4c9)

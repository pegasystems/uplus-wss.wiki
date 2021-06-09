The Uplus application supports two types of chat implementation:
- Chat using the Pega Digital Messaging platform - this configuration is supported in 8.5 and higher - This is the default and recommended configuration
- Chat using Pega Web Mashup - In this configuration, the chat is running inside a Pega Mashup and uses Pega Infinity UI generation. This configuration can be enabled on the settings page by checking the box "Connect using Legacy Web Chat mashup"

## Chat using the Digital Messaging platform

Once you configure your Chat channel, go to the installation tab to retrieve the code snippet to include in your application
![image](https://user-images.githubusercontent.com/29442140/110507014-a03dfc80-80cd-11eb-9e53-47fa24dee4ae.png)

Retrieve the ID and url and insert these values into the settings page
![image](https://user-images.githubusercontent.com/29442140/110506959-974d2b00-80cd-11eb-81f5-209d30f35544.png)

The Digital Messaging server allows to pass additional tags to the context data - see  https://community.pega.com/knowledgebase/articles/pega-customer-service-implementation-guide/86/context-data-web-messaging

![image](https://user-images.githubusercontent.com/29442140/121287884-6e952700-c8b0-11eb-8d34-68f5380eed86.png)

in order to pass these tags to the DMM, looks for the textarea under the Users tab of the Settings page. The tags are passed as a comma-separated list of tag=value,tag1=value1. When the chat is initialized, the PegaChatTags object will be set with those settings 

![image](https://user-images.githubusercontent.com/29442140/121288073-c764bf80-c8b0-11eb-8b1a-4053a3710a54.png)


## Chat using Pega Web Mashup

To setup a new Web Chat bot - you can review the following document for more details https://community.pega.com/knowledgebase/articles/pega-customer-service/step-6-configuring-and-deploying-web-chatbot

You can also follow this Pega Academy course https://academy.pega.com/module/configuring-web-chatbot/v2

1/ When logged in as the application built on CSSelfService, create a new channel interface of type 'Web Chatbot'. Enter a name for the Web Chatbot interface and configure the template operator to use in the 'Connection' tab. Save the channel interface

<img width="153" alt="Screen Shot 2020-03-23 at 4 38 34 PM" src="https://user-images.githubusercontent.com/29442140/77361019-dbacb300-6d24-11ea-82d4-a6798b390026.png">

3/ **If using Pega 8.4 or below**, 

   use the **Self-service configuration portal** (WebChatConfigurationPortal) to create a new configuration. Make sure to point the channel interface you created

<img width="1053" alt="Screen Shot 2020-03-23 at 5 08 24 PM" src="https://user-images.githubusercontent.com/29442140/77363449-229ca780-6d29-11ea-9204-48515bc6126d.png">

  - Click the download button to download the zip file to test if the chatbot is working.

  - Open the PegaHelper.js - you will find the application name and the botID

<img width="1042" alt="Screen Shot 2020-03-23 at 5 13 58 PM" src="https://user-images.githubusercontent.com/29442140/77364073-372d6f80-6d2a-11ea-81fb-60813c923189.png">

<img width="1234" alt="Screen Shot 2020-03-23 at 5 14 43 PM" src="https://user-images.githubusercontent.com/29442140/77364140-51ffe400-6d2a-11ea-841b-4ce0681b9608.png">
  
  - the config name is the name of the channel interface and the url is the 'Pega Application URL'

4/ If using **Pega 8.5** or higher, go to the Mashup tab in the interface channel and click on the 'Generate' button to generate a mashup configuration

<img width="1080" alt="Screen Shot 2020-03-23 at 4 36 26 PM" src="https://user-images.githubusercontent.com/29442140/77364364-aefb9a00-6d2a-11ea-8087-db0460b92deb.png">

5/ The url, config name (channel interface name), application name and bot id can all be mapped to the screen above
<img width="1263" alt="Screen Shot 2020-03-23 at 4 37 18 PM" src="https://user-images.githubusercontent.com/29442140/77361036-e2d3c100-6d24-11ea-9058-eedca1bdf8dd.png">

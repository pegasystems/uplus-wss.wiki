Uplus allows to render cases using the Pega Web Embed UI and Constellation UI 

![image](https://user-images.githubusercontent.com/29442140/210564072-19b1bfd7-ca74-47b0-b0a2-9e1d223c1092.png)

# Configuration

In App Studio, create a new Web Embed Channel
<img width="557" alt="web embed channel" src="https://user-images.githubusercontent.com/29442140/210564368-7bafe8e6-8ba1-4317-8322-679066d45135.png">

enter all the configuration and generate the code snippet - retrieve the clientID and staticContentURL and copy the 2 values under the Settings->General
![image](https://user-images.githubusercontent.com/29442140/210564951-c4070b64-5e89-420e-9808-5fb7d00d59a7.png)

In each mashup - you will also need to provide the application name (same as appAlias) and the URL (same as pegaServerURL)

# Hiding assignment header

When using pega web Embed, it is possible to hide the assignment header that contains the avatar, priority of the assignment and other details
![image](https://user-images.githubusercontent.com/29442140/210566230-944f8b57-e9ee-4a6e-b90c-2f6d6bf60ade.png)

to hide the header, check the checkbox for each mashup configuration

![image](https://user-images.githubusercontent.com/29442140/210565859-f01cc023-5cdd-493b-88ad-856da41a4b77.png)

Note: this feature is only supported with Pega 8.9 or higher



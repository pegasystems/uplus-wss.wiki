Uplus allows to render cases using the Pega Web Embed UI and Constellation UI 

![image](https://user-images.githubusercontent.com/29442140/210564072-19b1bfd7-ca74-47b0-b0a2-9e1d223c1092.png)

# Pre-Requisite

Before configuring Web-Embed, make sure that 

1. 3rd party cookies are enabled in your browser
2. Make sure that pop up for the Pega platform URL is not blocked
3. Same Site settings is set to None in Dev studio - under Configure->System->Settings->Cross-Site Request Forgery

![image](https://github.com/pegasystems/uplus-wss/assets/29442140/953b0184-fdb0-4f66-a477-7bf05dd7cc8c)

If the web-embed takes time to load, check the console.log of your browser for more details - Also check the url bar in your browser, to confirm that pop up are enabled and 3rd party are not blocked by checking the different icons

# Configuration

In App Studio, create a new Web Embed Channel
<img width="557" alt="web embed channel" src="https://user-images.githubusercontent.com/29442140/210564368-7bafe8e6-8ba1-4317-8322-679066d45135.png">

enter all the configuration and generate the code snippet - retrieve the clientID and staticContentURL and copy the 2 values under the Settings->General
![image](https://user-images.githubusercontent.com/29442140/210564951-c4070b64-5e89-420e-9808-5fb7d00d59a7.png)

In each mashup - you will also need to provide the application name (same as appAlias) and the URL (same as pegaServerURL)

# Passing data during initialization

It is possible to set init data when creating a case with Pega Web Embed - This is only for the create use case, not for the open case or open assignment use case - The init data are passed to the web component through the '**startingFields**' parameter - see [Documentation](https://docs-previous.pega.com/user-experience-cosmos-react/87/attributes-web-embed)

The fields you set in the startingFields attribute must be exposed in the DT **AllowedStartingFields**. For more information, see [Adding fields while creating cases in DX API v2](https://docs-previous.pega.com/pega-digital-experience-dx-api-overview/87/adding-fields-while-creating-cases-dx-api-v2).

Here is an example passing 3 fields
![image](https://user-images.githubusercontent.com/29442140/216086472-357685f4-3778-4cbc-a78c-92c6070a7f1f.png)

Make sure that the props are listed in AllowedFields DT
![image](https://user-images.githubusercontent.com/29442140/216087774-aca5631f-313d-4b04-8623-05d019d3ccfb.png)

When the case is created - the form is prepopulated with the values
![image](https://user-images.githubusercontent.com/29442140/216086783-f2641360-f43d-48f8-85a8-d884b562b357.png)

You can use this approach to set a property to indicate if the case was created with Pega Web Embed and use this as condition for changing the UI.

Note: the parameter 'startingFields' is not visible as attribute to pega-embed tag - to see if the values are correctly passed - you can use dev tools and get the value on the element directly
<img width="516" alt="image" src="https://user-images.githubusercontent.com/29442140/216108007-428eeb37-29df-4b30-ac44-8a30ff580c21.png">
 

# Hiding assignment header

When using pega web Embed, it is possible to hide the assignment header that contains the avatar, priority of the assignment and other details
![image](https://user-images.githubusercontent.com/29442140/210566230-944f8b57-e9ee-4a6e-b90c-2f6d6bf60ade.png)

to hide the header, check the checkbox for each mashup configuration

![image](https://user-images.githubusercontent.com/29442140/210565859-f01cc023-5cdd-493b-88ad-856da41a4b77.png)

Note: this feature is only supported with Pega 8.9 or higher



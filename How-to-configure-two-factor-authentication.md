To provide support for two-factor authentication, we rely on the Pega Platform to generate a One Time Password (OTP) that will be requested through the DX API v1 using the authenticate/ODP endpoint. This endpoint supports two options to send the OTP to the user, through email or SMS. Once the user enters the OTP in the Uplus application, the OTP is validated using the 2nd endpoint.
![image](https://user-images.githubusercontent.com/29442140/97818734-248cf880-1c72-11eb-9ff6-64e4aebb4cc8.png)

Two factor authentication can be configured for the Uplus application through the 'General' category under the settings tab.
set the server based URL - make sure that it does not contain other path like '/prweb'. The server base url will be used to generate the url of the rest endpoint used for the OTP

Set the **sendmode** as email or sms. Note that sms requires some additional customization on the Pega Platform and is harder to setup than email notification.
![image](https://user-images.githubusercontent.com/29442140/97818708-f1e30000-1c71-11eb-80fd-d1df7e5be20d.png)

To use email notification, create a new email account under integration-resources - in the screenshot above, the email account is called **TestOTP**. Make sure that the account is configured for outbound emails. The ruleset of the email account needs to be accessible to the user that will be authenticated. Make sure to store the instance in the same ruleset as the application used by the user.

To send the email to your account, you will need to set the **OTP send to** field - this field is configured under the Users category and will accept an email (if the sendmode is set to email) or a phone number (if the sendmode is set to sms). The **OTP send to** field is configured for each user.
![image](https://user-images.githubusercontent.com/29442140/97818844-e8a66300-1c72-11eb-8e0c-222f88922518.png)

If the DX API for the authenticate/ODP endpoint fails, it is likely that the pega username and pega password is incorrect. When calling this api, these 2 parameters are sent using basic authentication.

After turning on this feature and entering the username password, the login overlay will ask for the OTP
![image](https://user-images.githubusercontent.com/29442140/97818976-b6493580-1c73-11eb-9bf1-092fead24ca3.png)

This feature is also implemented on the phone version of the Uplus app either through the overlay or in the full login page.
![image](https://user-images.githubusercontent.com/29442140/97819067-4ab39800-1c74-11eb-9b02-3866a18039b4.png)


Note: Special thanks to Piotr Koszela for implementing the two-factor authentication feature and providing a detailed branch with the changes.
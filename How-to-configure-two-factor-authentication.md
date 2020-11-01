To provide support for two-factor authentication, we rely on the Pega Platform to generate a One Time Password (OTP) that will be requested through the DX API v1 using the authenticate/ODP endpoint. This endpoint supports two options to send the OTP to the user, through email or SMS. Once the user enters the OTP in the Uplus application, the OTP is validated using the 2nd endpoint.
![image](https://user-images.githubusercontent.com/29442140/97818734-248cf880-1c72-11eb-9ff6-64e4aebb4cc8.png)

Two factor authentication can be configured for the Uplus application through the 'General' category under the settings tab.
set the server based URL - make sure that it does not contain other path like '/prweb'. The server base url will be used to generate the url of the rest endpoint used for the OTP

Select the sendmode as email or sms. Note that sms requires some additional customization on the Pega Platform and is harder to setup than email notification.
![image](https://user-images.githubusercontent.com/29442140/97818708-f1e30000-1c71-11eb-80fd-d1df7e5be20d.png)

To use email notification, create a new email account under integration-resources. Make sure that the account is configured for outbound emails. The rule of the email account needs to be accessible to the user that will be authenticated. Make sure to store the instance in the same ruleset as the application used by the user.

To send the email to your account, you will need to set the OTP send ID - this field will accept an email if the sendmode is set to email or a phone number is the sendmode is set to sms.
![image](https://user-images.githubusercontent.com/29442140/97818844-e8a66300-1c72-11eb-8e0c-222f88922518.png)


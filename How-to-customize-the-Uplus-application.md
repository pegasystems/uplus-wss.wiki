## Deploying Uplus on your own server

Because the Uplus application is running as a single page application (SPA), it can run on any application server and will load all the functionality from the 'index.html' top level file. Running on the same server as the Pega Platform will avoid cross-origin issues and will also provide the ability to run the Uplus application with a pre-defined set of default case types, removing the need for users to upload a config file.

To customize the Uplus application, 

1. download the latest war file uplus-wss-<version>.war
from [the uplus-wss github release distribution](https://github.com/pegasystems/uplus-wss/releases). 
2. copy the war file in the ‘webapps’ folder
![image](https://user-images.githubusercontent.com/29442140/110794451-c5ed1200-8243-11eb-99fa-6ea5c57b00c2.png)
3. unzip the war file - it should create a uplus-wss_1.3.1 folder
![image](https://user-images.githubusercontent.com/29442140/110794501-d1d8d400-8243-11eb-9829-1b9c5f2c5d8d.png)
4. delete the .war file
5. rename the folder to your preference - for example 'uplus'
6. change the content of the folders for customization - each industry has its own folder

## Customizing the application

The zip file contains a directory for each industry. Inside each industry folder, apply the following steps to customize the Uplus application:
- To change the default settings with preloaded configuration, update the file config-settings.js. Note that the default server settings are only used the first time you access the uplus app - If you go to the Settings page and update any settings or upload a new config file, all the configuration will run from your browser (settings are stored in local storage) - To reset your configuration and use the server-side settings, click on 'Reset to default' in the settings page.

- To customize the logo or images, replace the images in the 'img' folder. 

- To change the default color, update the color in the file 'override.css' file located in the 'css' folder

- To change the different text sentences, edit the file 'lang-en.js' located in the 'i18n' folder

- To translate the application in a different language, create a new file 'lang-<language-iso>.js' in the same 'i18n' folder by doing a saveAs of the 'lang-en.js' file - then translate every key into the appropriate language. Once done, edit the settings 'config-settings.js' file located in the 'js' folder and add the language to the 'languages' property. Also add a new key lang_xx='YYY' to all the language files that will point to the name of the language in the current language (search for lang_en). To change the default language, update the property 'defaultlocale' in the same config-settings.js page. After these changes on the server, do not forget to click on 'Reset to default' to wipe out the configuration stored in your browser local storage and reload from the server default config.

## Fixing the redirect and browser refresh issues

**Important Note:** This change is not needed if you are using the war file provided in the distribution file or using the latest files from the docs folder. the war file already contains the update web.xml to deal with the redirect. see [https://github.com/pegasystems/uplus-wss/blob/master/docs/WEB-INF/web.xml](https://github.com/pegasystems/uplus-wss/blob/master/docs/WEB-INF/web.xml)
 
You need to configure your tomcat server to use the 404.html file that is present in the root directory. This file is used to handle browser refresh and redirect to the correct url if the url is not found. 

Add a new file called web.xml inside the webapps/uplusapp/WEB-INF folder with the following changes

![image](https://user-images.githubusercontent.com/29442140/97442605-69c2ca80-1900-11eb-8dc6-fab8aa597412.png)


## Changing the overview screen
- To change the account overview screen, edit the file 'config-flow.js' located in the 'js' folder

In this file you can configure how many services are displayed - just add or remove the json objects in the accountpicker array.
![image](https://user-images.githubusercontent.com/29442140/96192601-55e89300-0f14-11eb-9648-117432c13e02.png)

Avoid entering string directly in this file and only use keys - the translation of every key will be in the lang-xx.js file under the i18n folder.
![image](https://user-images.githubusercontent.com/29442140/96192673-82041400-0f14-11eb-9be7-a570b8c3b07f.png)


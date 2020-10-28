## Deploying Uplus on your own server

Because the Uplus application is running as a single page application (SPA), it can run on any application server and will load all the functionality from the 'index.html' top level file. Running on the same server as the Pega Platform will avoid cross-origin issues and will also provide the ability to run the Uplus application with a pre-defined set of default case types, removing the need for users to upload a config file.

To customize the Uplus application, download the latest zip file uplus-wss-<version>.zip
from [the uplus-wss github release distribution](https://github.com/pegasystems/uplus-wss/releases). The files in this folder are static HTML files that can be dropped in any application server or web server like Apache tomcat.

## Customizing the application

The zip file contains a directory for each industry. Inside each industry folder, apply the following steps to customize the Uplus application:
- To customize the logo or images, replace the images in the 'img' folder. 

- To change the default color, update the color in the file 'override.css' file located in the 'css' folder

- To change the different text sentences, edit the file 'lang-en.js' located in the 'i18n' folder

- To translate the application in a different language, create a new file 'lang-<language-iso>.js' in the same 'i18n' folder by doing a saveAs of the 'lang-en.js' file - then translate every key into the appropriate language. Once done, edit the settings 'config-settings.js' file located in the 'js' folder and add the language to the 'languages' property.

## Fixing the redirect and browser refresh issues

You need to configure your tomcat server to use the 404.html file that is present in the root directory. This file is used to handle browser refresh and redirect to the correct url if the url is not found. 

Add a new file called web.xml inside the webapps/uplusapp/WEB-INF folder with the following changes

<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee
                      http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd"
  version="3.1"
  metadata-complete="true">

  <display-name>Uplus application</display-name>
  <description>
     The Uplus application is a typical web application built as a Progressive Web Application (PWA) with one of the latest framework (Vue.js). It showcases how a Single Page Application (SPA) can be integrated with the Pega Platform around Mashup, Co-Browse, Pega chat and Knowledge Management as well as with Customer Decision Hub for offers and realtime streams
  </description>
  <error-page>
	  <error-code>404</error-code>
	  <location>/404.html</location>
  </error-page>
</web-app>


## Changing the overview screen
- To change the account overview screen, edit the file 'config-flow.js' located in the 'js' folder

In this file you can configure how many services are displayed - just add or remove the json objects in the accountpicker array.
![image](https://user-images.githubusercontent.com/29442140/96192601-55e89300-0f14-11eb-9648-117432c13e02.png)

Avoid entering string directly in this file and only use keys - the translation of every key will be in the lang-xx.js file under the i18n folder.
![image](https://user-images.githubusercontent.com/29442140/96192673-82041400-0f14-11eb-9be7-a570b8c3b07f.png)


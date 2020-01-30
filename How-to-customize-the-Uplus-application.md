To customize the Uplus application, download the latest zip file uplus-wss-<version>.zip
from [the uplus-wss github release distribution](https://github.com/pegasystems/uplus-wss/releases). The files in this folder are static HTML files that can be dropped in any application. Because the Uplus application is running as a single page application (SPA), it can run on any application server and will load all the functionality from the 'index.html' top level file.

The zip file contains a directory for each industry. Inside each industry folder, apply the following steps to customize the Uplus application:
- To customize the logo or images, replace the images in the 'img' folder. 

- To change the default color, update the color in the file 'override.css' file located in the 'css' folder

- To change the different text sentences, edit the file 'lang-en.js' located in the 'i18n' folder

- To translate the application in a different language, create a new file 'lang-<language-iso>.js' in the same 'i18n' folder by doing a saveAs of the 'lang-en.js' file - then translate every key into the appropriate language. Once done, edit the settings 'config-settings.js' file located in the 'js' folder and add the language to the 'languages' property.

You need to configure your tomcat server to use the 404.html file that is present in the root directory. This file is used to handle browser refresh and redirect to the correct url if the url is not found. Edit the file web.xml and edit the location to point to the 404.html present in the zip file. 
![image](https://user-images.githubusercontent.com/29442140/73496758-4c6bca80-4387-11ea-8e17-39fa1fd6dd92.png)
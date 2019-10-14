To customize the Uplus application, download the latest zip file uplus-wss-<version>.zip
from [the uplus-wss github release distribution](https://github.com/pegasystems/uplus-wss/releases). The files in this folder are static HTML files that can be dropped in any application. Because the Uplus application is running as a single page application (SPA), it can run on any application server and will load all the functionality from the 'index.html' top level file.

- The folder contains a directory for each industry. To customize the logo or images, replace the images in the 'img' folder. 

- To change the default color, update the color in the file 'override.css' file located in the 'css' folder

- To change the different text sentences, edit the file 'lang-en.js' located in the 'i18n' folder

- To translate the application in a different language, create a new file 'lang-<language-iso>.js' in the same 'i18n' folder by doing a saveAs of the 'lang-en.js' file - then translate every key into the appropriate language. Once done, edit the settings 'config-settings.js' file located in the 'js' folder and add the language to the 'languages' property.
### Setting Up Ionic
1. Install NodeJS (https://nodejs.org/en/download/)  
If you already have NodeJS, verify you have version 6 or greater by using `node -v` in your command line.

2. Install the Cordova and Ionic dependencies through your command line with `npm install -g ionic cordova`  
You may need to run `sudo npm install -g ionic cordova` or run your command prompt as administrator.

3. To start a test project run `ionic start testProject tabs --v2` in your command line.  
This will create a new directory in your current directory named `testProject`.  
The `tabs` tells ionic to build the app using the _tabs_ template.  
By default, it will create an Ionic v1 project so you need to specify `--v2`

4. Move into directory you just created `cd testProject`

5. Start a development server with `ionic serve`  
This will build the project and open the preview in your browser.  
Optionally add the `--lab` parameter which allows you to see how it will render on different devices
***
**Other things to look into**  
[Ionic v2](https://ionicframework.com/docs/) - The docs for Ionic v2 have tons of resources.  
[SASS](http://sass-lang.com/) - A language to clean up how your development CSS looks, compiles to CSS so it is not required.  
[NodeJS](http://tutorialspoint.com/nodejs/) - A Javascript framework that is used in the back end of Ionic apps.  
[IntelliJ](https://www.jetbrains.com/idea/) - IDE primarily for Java but it has a [Cordova plugin](https://plugins.jetbrains.com/idea/plugin/7436-phonegap-cordova-plugin) which works with ionic.
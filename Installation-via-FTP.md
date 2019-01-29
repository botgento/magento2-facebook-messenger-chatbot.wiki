Download the latest extension archive which entitled with _**Botgento_Base_x.x.x.zip**_ from the [release tab](https://github.com/botgento/magento2-facebook-messenger-chatbot/releases) and follows below steps. Its recommend to checking [Prerequisites](https://github.com/botgento/magento1-facebook-messenger-chatbot/wiki/Compatibility#prerequisites) before installing.

**1. Extract downloaded package**
* Extract the downloaded extension archive into your local system.

***
**2. Connect FTP and upload extension files.**
* Connect your Magento store FTP using any FTP client application. 
* After connecting, switch your current directory to Magento root folder.
* Create new folders **Botgento/Base** inside your **MAGENTO_ROOT/app/code** directory and upload the local extracted files/folders to into that directory.

***
**3. Activate plugin**
* Execute following commands in Magento root directory:
```
php bin/magento setup:di:complie
php bin/magento module:enable Botgento_Base
php bin/magento setup:upgrade
php bin/magento cache:clean
```
* Deploy static content using below command:
```
php bin/magento setup:static-content:deploy
```

***
**4. Verify installation**
* You can find the Botgento extension settings under _**Store**_ >> _**Configuration**_ >> _**Botgento**_ >> _**Botgento**_
* You need to re-login to Admin panel in case if you unable to access or 404 page appears on setting page.
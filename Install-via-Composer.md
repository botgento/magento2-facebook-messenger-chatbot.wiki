Magento 2 use [Composer](https://getcomposer.org/) to manage components and their dependencies.

### Prerequisites
Before you continue, you must go through the following things:
* [Compatibility](https://github.com/botgento/magento2-facebook-messenger-chatbot/wiki/Compatibility) with your Magento Store
* Check if a composer is installed by running ***`composer -v`*** command otherwise [install composer](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-osx) first.

### Install Botgento Extension
**1. Connect SSH console**
* Open any SSH client utility for e.g. [Putty](https://www.putty.org/).
* Connect your Magento store with relevant user and privileges.
* Switch your current directory to Magento root.
* Enter following command in the root directory:
```
composer require botgento/facebook-messenger-chatbot
```

***
**2. Activate plugin**
* Execute following commands in Magento root directory:
```
php bin/magento module:enable Botgento_Base
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento cache:clean
```
* Deploy static content using below command:
```
php bin/magento setup:static-content:deploy
```

***
**3. Verify installation**
* You can find the Botgento extension settings under _**Store**_ >> _**Configuration**_ >> _**Botgento**_ >> _**Botgento**_
* You need to re-login to Admin panel in case if you unable to access or 404 page appears on setting page.
1. Enable the developer mode
> command: php bin/magento deploy:mode:set developer or un-comment the developer command in file: .htaccess
2. Enable Magento error notifications
> file: pub/errors/ local.xml.sample rename to file: local.xml.;
3. Enable php display errors
> file: app/bootstrap.php, un-comment ini_set('display_errors', 1);
4. Path hint
Enable path hints
> login Magento admin, go to Store -> configuration -> Advanced developer -> in Debug enable Template hints
 
[Source information Magestore](https://www.magestore.com/magento-2-tutorial/debug-technique-in-magento-2/)
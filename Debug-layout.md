**Find out which layout files get loaded**
```
File: {root}/vendor/magento/framework/View/Model/Layout/Merge.php OR 
File: {root}/lib/internal/Magento/Framework/View/Model/Layout/Merge.php
Function:_loadFileLayoutUpdatesXml Line: 681
Action: echo $file->getFilename(); in foreach.
```
**Other option**
```
Create a small module that listens to the layout_generate_blocks_after event
[Stackexchange answer](https://magento.stackexchange.com/a/98078)
In the var/log it will show all the loaded xml layouts
```

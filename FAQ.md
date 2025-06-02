## Q. I have defined the "Allows users to see add button" permissions, but I can't see the add button on my Entity Reference field, which references only one content type.

A. When only one content type is defined in Entity Reference field, the module also checks if user has the permission to "create X content" (where X is the content type) or has the permission "Administer content" (machine name "administer nodes").

## Q. I don't see any buttons on my form.

A. Please check if your field has Entity connect buttons enabled. By default, there are disabled.

## Q. I already have a lot of Entity Reference fields, and I don't want manually enable Entity connect buttons on them. What can I do?

A. You can change the default parameters on the admin/config/content/entityconnect page and the desired "Buttons display Parameters" to "On". That will activate buttons for all your fields. Of course, you can always override parameters on your field instance.

## Q. I don't want the default CSS icons to be display. I want to display the help text after the icon.

A. You can change default parameters on the admin/config/content/entityconnect page and set "Icons display Parameters" to "Text only" or "Icons + Text".
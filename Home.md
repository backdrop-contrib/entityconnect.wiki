The Entity connect module expands the Entity Reference and References (node reference and user reference) auto-complete fields by adding "Add new content" and "Edit content" buttons.

The "Add new content" button will allow a new entity to be added via an add form, and then return the user to the original form.

The "Edit content" button will take the user to the edit form of the referenced entity, and then return them when they are done editing.

This module is based off the [Node Connect](https://www.drupal.org/project/nodeconnect) module.


Left over from the readme file:

4.1 If you set default button visibility to ON
  4.1.a Go to a form (add or edit form) which contain an entityreference field
        and you should see an add (+) and/or edit (pencil) button after your field.
4.2 If you set default button visibility to OFF
  4.2.a Go to fields administration for the entity you want to alter (e.g.,
        admin/structure/types/manage/page/fields)
  4.2.b Edit an entityreference field and active it for that field (Display
        Entity Connect "edit" button / Display Entity Connect "add" button)

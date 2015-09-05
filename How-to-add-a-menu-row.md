The menu is populated by the methods populateMenuGuest and populateMenuMember.
populateMenuGuest is for population the menu before user login and populateMenuMember is for after user login.

To add a row in the menu, add a row in the menu data.
For example, to create a menu with one "Logga in" row:

     var mnuRows = [
     {"id":"mnuLogin","label":"Logga in","function":doMenuLogin}
     ];

The **id** value is used to identify the row element, the **label** is the string shown in the menu row, **function** is the function to call when the menu row is clicked on.


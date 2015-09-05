first, add a menu row, see [[how-to-add-a-menu-row]]  
Then create the function called when clicking on the menu row:  

    function doMenuWelcomePage() {

      $("#nav-expand").prop('checked', false);
      populateMainContent("welcome");

    }

This will populate the main page holder with the content fetch from the backend with id "welcome"

call the function enableEditable to allow online editing of the content.
first, add a menu row, see [[how-to-add-a-menu-row]]  
Then create the function called when clicking on the menu row:  

   function doMenuHelloWorld() {

      /* close the menu */
      $("#nav-expand").prop('checked', false);

      var html = "<div id='hello world'>Hello world!</div>";
      $("#main_content").attr("what", "helloWorld").html(html);

    }

This will populate the main page holder with "Hello world!"
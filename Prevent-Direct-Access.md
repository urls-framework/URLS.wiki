When you are building your app, you may want to prevent users from accessing the page directly by typing it into the URL. For example, if your file is stored at `templates/about.php`,  you want your users to access it like `https://yoursite.com/about/` not `https://yoursite.com/templates/about.php`. Because all requests that do not point to existing files go though your settings file, you can do this by checking if a variable in your settings file exists at the beginning of the page.
1. Select a variable in your settings file. `$BASE_URL` is best because it is required to exist in the settings file.
2. Add the following to the top of every file you do not want to allow direct access to:
   ```PHP
   <?php
   if (!isset($GLOBALS['BASE_URL'])) {
       die('You cannot access this file.');
   } ?>
   ```
3. You can add anything inside the `if` statement. Just make sure to call the `die()` or `exit()` function or else the page will still display. You also cannot use the `urls_403()` function or any other URLS function in the `if` statement.
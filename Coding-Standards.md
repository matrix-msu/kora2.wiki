When writing code for KORA, please follow the following code guidelines:

* All front-end code files (i.e. files in the root directory) must include the GPLv2 license. Simply copy/paste the message from another source code file.
* Line endings in files should be UNIX-format rather than Windows or Macintosh format.
* Tabs and indentations are to be represented with four (4) spaces rather than a literal tab character. This is to be enforced in all code files, not merely PHP files.
* Comments – All code must be verbosely commented. Wherever possible, comments should conform to the Doxygen standard:
    * blocks starting with /** before functions which describe the purpose and arguments the function takes
    * Regular comments starting with ///
* Any assumptions on states of variables or of the system should be explicitly stated in comments immediately preceding the block of code to which they apply.
* Brackets – In a given file, please use one of the following two formats. The choice is yours, but please use the same format uniformly across any given file. If you are working in an existing file, please try to conform to its standard rather than changing all brackets to your preferred style
    * Brackets on the same line, closing brackets on own line:

         if (a == b){
         code....
         }

* All Brackets on their own line:

    if (a == b)
    {
    code...
    }

* **All user input, regardless of source is to be treated as unsafe**. This is why. This applies to information entered in forms, GET, POST, and REQUEST data, and data in uploaded or imported files. Unless the information comes from a hard-coded in-system variable or from a variable such as a SESSION variable which is known to be safe, it must be escaped before being used in a database query, shell command, or any other use susceptible to ingestion attacks. The escape and xmlEscape functions in _includes/utilities.php_ should be useful towards these goals. For more information on input validation, click here.
* All XML parsing is to be done with the SimpleXML library. Numerous examples of how to use this library can be found throughout the KORA codebase or on http://php.net.
* When forced to choose between two seemingly equal alternatives, choose the more readable and maintainable one over one with a potential minor performance improvement.
* Always restrict access to data or functionality as much as possible using permission groups and levels (described later in this document).
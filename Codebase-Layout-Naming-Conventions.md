PHP files in the KORA codebase are named in camel case (that is, the first letter of the filename in lower case, with all succeeding letters in lower case except for the first letter of each succeeding word, which is in upper case) without prefix according to their function. Any verbs are to be in the present-tense imperative form. Thus, the proper name for a page dedicated to adding a scheme is “addScheme.php”. Using abbreviated forms of words, such as “Assoc” for “Associator”, is acceptable and even encouraged when necessary to keep file names of reasonable length. Files should be encoded with UNIX line endings.

Wherever possible (i.e. not forbidden by code license), all file of any extension should confirm to these guidelines. Certain exceptions, such as the LICENSE file (which contains a copy of the GNU Public License [GPL] v2) will be tolerated, but please try to keep to the standard as much as possible.

The KORA codebase is contained in the primary trunk directory as well as a number of subdirectories. In general, code files should be located as close to the root directory as possible. It is preferrable to not go any deeper than two levels past the root trunk directory unless absolutely necessary. Any directory or subdirectory in the KORA tree should contain an index.php page which refers the user to the directory above itself (except of course, for _trunk/index.php_) to thwart attempts of users to view directory listings. The majority of files for the front end operations of KORA are in the root directory of the tree; the subdirectories and their purposes are listed below, with directories useful in coding highlighted in bold.

* _trunk/ajax_ – This directory contains all the functionality to handle AJAX JavaScript calls in KORA
* _trunk/api_ – This contains 2 major search APIs for external applications that are listed below
    * ORM API – Uses several internal search functions to retrieve data from KORA
    * RESTful API – Provides restful standard functionality (get, posts, edit, and delete) for interacting with data in KORA
* _trunk/ckeditor_ – Contains supporting files to allow for rich text editing
* _trunk/controls_ – This directory contains the controls used to store data in KORA. A description of the overall Object-Oriented model for designing and writing controls is included later in this guideline
* _trunk/css_ – This directory contains no code files; instead, it contains stylesheets for controlling the display of pages in KORA
* _trunk/docs_ – Contains php documentation for the various classes and functionalities in KORA
* _trunk/files_ – This directory does not contain code, but instead is used for storing files with data in KORA
* _trunk/images_ – Again, this directory contains no code, but contains images used in the layout of KORA
* _trunk/includes_ – This directory contains a number of files and routines useful to KORA pages.
    * clientUtilities.php contains a set of functions potentially useful in developing front end websites or in writing functions inside of KORA, while utilities.php contains an extensive library of functions used in accessing and processing data inside of KORA.
    * System configuration variables are located in conf.php and required.php. In general, settings that users of KORA could configure themselves should go in conf.php (they should be placed in conf.php.dist.php, as conf.php is not stored in the code repository as it changes in each installation of KORA). Please use the define command for any system-wide variables whenever possible.
    * The koraSearch.php file contains a powerful search library for use in front-end sites wishing to extract data from KORA.
    * The pbSearch.php file is used solely for emulating the behavior of a search function from the previous generation of KORA. It should not be used for development of new frontends under any circumstances.
    * Files starting in Dublin are the files that allow KORA to take advantage of DublinCore metadata.
    * Includes.php is required for all front end pages and is used to populate code with necessary models and JavaScript files (brings functionality into the webpage).
* _trunk/install_ – This directory contains the files necessary to run the KORA installer. After a KORA system is installed, the contents of this directory should be deleted; as such, no code should be placed in this directory.
* _trunk/javascripts_ – Contains JavaScript and jQuery code for handling front end and AJAX events in KORA
* _trunk/local_– Contains supporting files for translation in KORA (as of Spring 2015, it supports German and French)
* _trunk/model_ – Contains the php classes used in KORA
    * manager.php is a singleton class that serves as a backbone for all the operations within KORA. It operates and manages the system as KORA is used.
    * manager.php contains several commonly used functions as well as tracking important session information.
* _trunk/plugins_ – Similar to WordPress, it allows users to apply extra functionalities using a built-in plugin platform
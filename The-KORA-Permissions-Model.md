# Permissions Levels

KORA is underlined with a permissions model designed to restrict access to data to only those with the proper authorization. With the exception of System Admin, all of these rights are project-oriented and are managed via project user groups. This document provides an overview of the various permissions levels and their intended goals to ensure that corresponding permission settings will be appropriately selected when coding pages in KORA. By default, any user with access to a project has read-only access to view and search records in that project. The levels of permissions defined in includes/required.php and are as follows:

* VIEW_SEARCH – This allows the user to view and search records within a KORA project
* INGEST_RECORD – This allows users to ingest records into a project or edit existing records in the project. It does not cover deleting records or turning them into presets.
* DELETE_RECORD – This allows users to delete records.
* EDIT_LAYOUT – This covers most alterations to a scheme's layout, such as adding, deleting, editing, or reordering controls. It also includes turning records into presets and managing a project's presets.
* CREATE_SCHEME – This allows a user to create a new scheme
* DELETE_SCHEME – This allows a user to delete an existing scheme
* EXPORT_SCHEME – This allows a user to export a scheme into an external format or import a scheme from an external format. As of KORA 1.0.0, this functionality is not yet implemented, but it is in planning stages.
* MODERATOR – This allows a user to approve and deny records that are publicly ingested outside of KORA
* PROJECT_ADMIN – Project Administrators are assumed to have all the above rights for their project; as well they have other rights related to the administration of their projects such as the ability to create, modify, and delete permission groups and set the members of those groups
* System Administrator (“KORA Admin”) – System Administrator is a KORA-wide title, and is in some ways analogous to the UNIX “root” user. SysAdmins have PROJECT_ADMIN rights to all projects, as well as access to system-level functions such as managing Dublin Core tables and user accounts

# Checking For/Requiring Permissions

The user and manager models contain a number of useful functions for checking the permissions of the current user. These permissions are represented by hexadecimal values. **When performing any permissions checks, do not forget to also check for Project Admin and/or System Admin rights.**

A more commonly used function is the User::HasProjectPermissions function, which accepts both a permissions value (this can be a summation or bitwise OR of multiple permissions if such a thing is called for, in which case the function will return true if the user has any of the specified permissions) and a project ID, and returns a boolean indicating whether the user has the specified permissions in the specified project.

A set of helper functions, User::IsLoggedIn, User::IsProjectAdmin, and User::IsSystemAdmin, will check for their respective levels of access and return booleans with the answer.

The most useful way to enforce access, however, are the various require functions in the manager model. These functions check for a certain level of access and, if access is not found, use a header redirect to either a programmer-specified page or a default page (often project/scheme selection or login, depending on the level of access checked for), followed by a die() statement which ensures that users without the proper level of authentication will never get to any code after such a command. It is important to note, however, that since the functions use a header redirect, any require commands should be placed before any output is sent and before _Manager::PrintHeader_ is included.

The require functions are (specified with their default redirect pages):

* Manager::RequirePermissions($permissions, $location='index.php') – Checks for the specified permissions in the same manner as the hasPermissions function (that is, if a sum of permissions is passed, it will allow a user through who has any of the specified permissions). This function has no default location, as it could be used in a number of places.
* Manager::RequireProject($location='selectProject.php') – Checks if a user has currently selected a project.
* Manager::RequireProjectAdmin($location='selectScheme.php') – Checks if a user is an administrator of the current project.
* Manager::RequireScheme($location='selectScheme.php') – Checks if a user has currently selected a scheme
* Manager::RequireSystemAdmin($location='index.php') – Checks if the user is a System/KORA Administrator.

# Accessing Information about the Current Project/Scheme/User

Developers can access the current project scheme record and user from both php server side code and javascript front end code. For php, these pieces of information are stored in variables in the manager model and can be accessed using the required get functions. For the front end, users can use jQuery functions to retrieve the information from the div tag with the ID, kora_globals.


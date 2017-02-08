For each control type, there are more options available from the “Edit” menu (see the Editing a Control tutorial). These options allow you to refine what sorts of information can be uploaded into that control and how that information will be displayed in the final digital record.

This Appendix walks you through those options, explaining what they mean and how they can be manipulated to fit your purposes. To use this Appendix, find the control type you wish to edit and follow along as the options are explained. This document will work best if you open the Edit Controls page (see the Editing a Control tutorial) and follow along as you edit controls.

### Date

**Date Range**- This option allows you to restrict the year dates available during the record ingestion process. The start date will be the earliest possible date shown and the end date will be the most recent date shown. This option defaults to range from 1970-2070.

**Date Format**- This option allows you to determine the format for dates entered into your KORA database. Three options are available. This option defaults to MM DD, YYYY.

**Default Value**- Entering a date in this field will make that date automatically fill in on any record ingested in this scheme. Although this can be changed during record ingestion, this date would be the default in all records for this scheme. This option currently defaults to nothing.

**Show Era Control**- Enabling this control allows the user to specify the era (BCE or CE) during a record’s ingestion. If this control is disabled, all dates entered are assumed to be CE. The default for this option is disabled.

 

### Date (Multi-Input)

**Date Range**- This option allows you to restrict the year dates available during the record ingestion process. The start date will be the earliest possible date shown and the end date will be the most recent date shown. This option defaults to range from 1970-2070.

**Date Format**- This option allows you to determine the format for dates entered into your KORA database. Three options are available. This option defaults to MM DD, YYYY.

**Default Value**- Entering dates in this field will make those dates automatically appear in the date box for any record ingested in this scheme. Although these dates can be removed and new dates entered during record ingestion, these dates would appear automatically all records for this scheme. This option currently defaults to nothing.

**Show Era Control**- Enabling this control allows the user to specify the era (BCE or CE) during a record’s ingestion. If this control is disabled, all dates entered are assumed to be CE. The default for this option is disabled.

 

### File

**Maximum File Size**- This option allows you to specify how large of a file can be uploaded during ingestion. The option specifies size in kilobytes (kB) and allows a zero (0) to be entered for no limit. The default value for this option is zero (unlimited).

**Allowed File Types**- This option allows you to provide the media types that are allowed to be uploaded for this control. You are allowed to enter as many file types as you desire. A complete listing of all approved file types is available in this option’s description field in KORA or at http://reference.sitepoint.com/html/mime-types-full for your convenience. This option defaults to having no restrictions.

Removal of a file type will not remove any of those file types that have already been ingested, but will disallow that file to persist if a record is edited.

_Note:_ If you are trying to restrict the file types to only allow images to be uploaded, it will be easier to use the Image control.

**Restrict File Types**- This option enables or disables the enforcement of the Allowed File Types option discussed above. Turing this on will restrict the allowable file types to only those specified in the Allowed File Types. The default value for this option is disabled.

**Archival Enabled**- This feature gives you the option of enabling or disabling fixity checking. Fixity checking is a process that KORA users to ensure the integrity of your archives. It allows you to make sure that the files you upload remain uncorrupted or unchanged. Fixity checking uses a process called checksum to scan your document and produce a really long number that’s a unique reflection of the data in that file. Later, you can go back and make sure that file has remained the same by re-running the fixity check program and comparing the two numbers. They should be identical. If they’re not, you will know that your file has been corrupted or tampered with.

 

### Image

**Thumbnail Size**- This option allows you to select the size of the thumbnail that KORA creates and shows in the search and edit interface for records. It takes two numerical inputs, width and height, which dictate the size of the thumbnail in pixels. These values default to 75 X 75.

**Maximum File Size** - This option allows you to specify how large of a file can be uploaded during ingestion. The option specifies size in kilobytes (kB) and allows a zero (0) to be entered for no limit. The default value for this option is zero (unlimited).

**Allowed File Types**- This option is not actually an option, but a list of allowed file types displayed for reference. The allowed file types are bitmap, gif, jpeg, and png.

**Archival Enabled**- This feature gives you the option of enabling or disabling fixity checking. Fixity checking is a process that KORA users to ensure the integrity of your archives. It allows you to make sure that the files you upload remain uncorrupted or unchanged. Fixity checking uses a process called checksum to scan your document and produce a really long number that’s a unique reflection of the data in that file. Later, you can go back and make sure that file has remained the same by re-running the fixity check program and comparing the two numbers. They should be identical. If they’re not, you will know that your file has been corrupted or tampered with.

 

### List

**List Options**- This option is where you define what list options will be made available to users in this control when they ingest records. You can add an infinite number of options and can re-arrange these options as you see fit using the “Up” and “Down” buttons. This field currently defaults to empty.

_Note:_ You must have some values populating this field in order for the List Control to work. If you do not input any values in this field, there will be no choices for the user to select during ingestion. You can fill this field either by hand in this control, or by using a preset list (see below), but this filed must be populated.

**Default Value**- This field allows you to choose one of the list options inputted in the field above and make it the default choice for all records ingested in this scheme. This means that that option will come pre-selected in all records. This currently defaults to none.

**Presets**- KORA comes pre-loaded with a number of list options that are commonly used (such as languages, U.S. states, and countries). If these are the options you wish to use, you can select this preset instead of filling in the entire list by hand. To do this, select the preset you wish to use and click ‘Use Preset”.

_Note:_ You will receive a warning message saying that, if you select this present, your actions “cannot be undone.” That means that if, previously to selecting this preset, you had entered a unique combination of options into the “List Options” field, using this preset will replace all those values and your list will not be saved. You can always change you mind and go back to your unique list; however, you will have to re-enter all the desired list values by hand.

This option currently defaults to “Boolean,” but is not activated as a preset. To remove a present, scroll to the “Remove Preset” option in this field and click “Use Preset.” You will be returned to a black field in the “List Options” box.

**Create New Preset**- If you’ve entered a list of options into the “List Options” field that you intend to use for another control in another scheme, enter a name for those options in this field and click “Save as Preset.” These list options will then be made available under that preset name from the “Presets” menu and can be used like any other presets in future projects. This field currently defaults to being blank and does not save your list options for future projects.

**Set AutoFill**- KORA can be programmed to automatically select a list value based on a user’s input in a previous control. For example, if you are archiving interviews and you know that all interviews which occurred in 1975-1977 took place in Denmark, you can program KORA to automatically select “Denmark” for this list control when a user enters a date from 1975-1977 in the date control.

Choose the control that you wish to be the “trigger control” (the control whose input will trigger an autofill in this control; in the previous example, the date control) and click “Select Control.” Choose the parameters for that control and the option you want to be autofilled from this control and click “Add.” This control currently defaults to nothing.

 

### List (Multi-Select)

**List Options**- This option is where you define what list options will be made available to users in this control when they ingest records. You can add an infinite number of options and can re-arrange these options as you see fit using the “Up” and “Down” buttons. This field currently defaults to empty.

_Note:_ You must have some values populating this field in order for the List Control to work. If you do not input any values in this field, there will be no choices for the user to select during ingestion. You can fill this field either by hand in this control, or by using a preset list (see below), but this filed must be populated.

**Default Value(s)**- This field allows you to choose one of the list options inputted in the field above and make it the default choice for all records ingested in this scheme. Unlike the List Control, the List (Multi-Select) allows you to have multiple default options. To set default value(s), select the desired option and click the à arrow to move it to the “Default Value” box. To remove an option from the “Default Value” box, select that option and click the ß arrow. This currently defaults to none.

**Presets**- KORA comes pre-loaded with a number of list options that are commonly used (such as languages, U.S. states, and countries). If these are the options you wish to use, you can select this preset instead of filling in the entire list by hand. To do this, select the preset you wish to use and click ‘Use Preset”.

_Note:_ You will receive a warning message saying that, if you select this present, your actions “cannot be undone.” That means that if, previously to selecting this preset, you had entered a unique combination of options into the “List Options” field, using this preset will replace all those values and your list will not be saved. You can always change you mind and go back to your unique list; however, you will have to re-enter all the desired list values by hand.

This option currently defaults to “Boolean,” but is not activated as a preset. To remove a preset, scroll to the “Remove Preset” option in this field and click “Use Preset.” You will be returned to a blank field in the “List Options” box.

**Create New Preset**- If you’ve entered a list of options into the “List Options” field that you intend to use for another control in another scheme, enter a name for those options in this field and click “Save as Preset.” These list options will then be made available under that preset name from the “Presets” menu and can be used like any other presets in future projects. This field currently defaults to being blank and does not save your list options for future projects.

 

### Record Associator

Still need text here.

### Text

**Size**- This option allows you to define the size of the text box. It has two variables, rows and columns, which take only positive, whole numbers (i.e. 5, 89, 32). The “Rows” variable affects the height of the text box and the “Columns” variable affects the width. The larger the numbers inputted here, the larger the text box will be. The default value for “Rows” is 1; the default value for “Columns” is 25.

**Regular Expression Match**- Regular Expression Match is a tool within KORA that allows you to decide how KORA will search the text a user inserts into this control. If, instead of using standard search features, you want KORA to use Perl-style RegEx searching, you can tell KORA that here. Enabling RegEx matching enables you to use RegEx syntax to do advanced searches.

_Note:_ Enabling RegEx searching replaces common search behavior (like the use of asterisks, plus signs, question marks, etc.) If you don’t know what RegEx is, we recommend leaving this feature in the default off position as it may hinder your search efforts later on.

 

**Default Value**- This text box can be used to enter text that will automatically appear in the text box for this control during record ingestion. This feature can be used to save time and user effort. For example, if all the images in your collection will have the same copyright information, you can enter that data here and it will automatically appear in every record entered in this scheme. The default for this option is blank.

**Presets**- KORA comes with preset options that will help format and restrict the type of text information your users can upload during record ingestion. For example, selecting the “URI or URL” preset will program KORA to allow only URLs to be inserted in this text box. Here are some other preset options:

* Decimals- Will only allow decimal numbers to be input
 
* Integer- Will only allow integer numbers (whole numbers) to be input
URL or URI- Will only allow URL/URI entries to be input; input must begin with http://, ftp://, or https:// .
 
* Remove Preset- This removes any presets you have entered, and will allow users to enter any input into the control

**Create New Preset**-

**Editor**- This option allows you to choose between using plain text in your record or rich text.

**Plain Text**- Turning on plain text means that, if a user copies-and-pastes into this text field, KORA will only retain the text itself, without any formatting (bolds, underlines, italics, etc.)
 

**Rich Text**- Turning on rich text means that, if a user copies-and-pastes into this text field, KORA will retain both the text and the formatting information.
 

### Text (Multi-Input)

**Regular Expression Match**- Regular Expression Match is a tool within KORA that allows you to decide how KORA will search the text a user inserts into this control. If, instead of using standard search features, you want KORA to use Perl-style RegEx searching, you can tell KORA that here. Enabling RegEx matching enables you to use RegEx syntax to do advanced searches.

_Note:_ Enabling RegEx searching replaces common search behavior (like the use of asterisks, plus signs, question marks, etc.) If you don’t know what RegEx is, we recommend leaving this feature in the default off position as it may hinder your search efforts later on.

**Default Value**- This text box can be used to enter text that will automatically appear in the text boxes for this control during record ingestion. The Text (Multi-Input Control allows you to have multiple default vales. These default values can then be re-arranged using the “Up” and “Down” buttons. The default for this option is blank.

**Presets**- KORA comes with preset options that will help format and restrict the type of text information your users can upload during record ingestion. For example, selecting the “URI or URL” preset will program KORA to allow only URLs to be inserted in this text box. Here are some other preset options:

**Decimals**- Will only allow decimal numbers to be input
 

**Integer**- Will only allow integer numbers (whole numbers) to be input
URL or URI- Will only allow URL/URI entries to be input; input must begin with http://, ftp://, or https:// .
 

**Remove Preset**- This removes any presets you have entered, and will allow users to enter any input into the control
 

**Create New Preset**-

 

### Geolocator

**Controls List**- This option allows you to select the controls you want the Geolocator to use to find latitude and longitude information. For example, if you have a scheme that contains controls for Book Date, Publisher’s Name, Publisher’s Street Address, and Publisher’s State, you would only want the Geolocator to use the Publisher’s Street Address and Publisher’s State controls to find latitude and longitude information.

Select the controls you want the Geolocator to use by scrolling through the list and clicking on the desired control. After clicking on the control (it should now be highlighted in blue) click the “Add” button that is located right under the Controls List. The desired control’s name should now appear in the Selected Controls box.

_Note:_ You can select as many controls as needed from this list. Choose only those, however, that will give the Geolocator helpful information to search. You may also want to consider making the controls you select for the Geolocator to use required. If you don’t, users may not fill in all the controls (such as street address). This means that the Geolocator will not have sufficient information to find the latitude and longitude coordinates for your object.

**Selected Controls**- This field asks you to order the controls you selected from the Controls List in a way that will make the Geolocator work most efficiently. The Geolocator takes the information from these controls and then automatically searches the Internet to find the latitude and longitude information that matches your inputs. Thus, it’s important that you order the controls logically (i.e. City, State, Zip or Street Address, City, State). That way, when the Geolocator searches for that information, it can find results quickly.

_Note:_ The importance of this step cannot be overstated. If you leave the controls unordered (say you have Zip, State, Street Address), the Geolocator would enter these search terms into the Internet: 87421 Iowa 8903 Edgar Street. It’s highly unlikely that the Geolocator would be able to get good data results from that search. That’s why it’s critical to reorder the controls logically (i.e. 8903 Edgar Street, Iowa, 87241).

To re-order controls, select the control by clicking on it once and then use the “Up” and “Down” buttons to move the control as desired. You can also remove a control from this list by clicking on it once and then clicking “Remove.”

_Note:_ Reordering the controls in this feature does not change their order in the scheme. This only determines the order by which the Geolocator will pull information from your record to search for latitude and longitude.

**Update Geocodes**- This feature automatically updates the geocodes for every record entered under this scheme. This means that if you go back and add the Geolocator tool after you had already ingested some records, updating geocodes will mean that KORA will go back and do Internet searches on all previously ingested records to try to find latitude and longitude information. Updating the geocodes also means that KORA will re-search all records to make sure that you have the most up-to-date information.

Clicking on Update Geocodes performs this function. When you click on “Update Geocodes” you will receive a warning message stating that the process may take a while and that all existing data will be replaced. Proceed only if you are confident you want to update the geocodes.
## Search Tokens

In keeping with the KORA Permissions model and the practice of restricting access to data to only those with authorization, external queries to the search database require a search token – a 24-character random hexadecimal string which can have access to search one or more projects in a KORA system. For a more detailed description of search tokens and how they are created inside KORA, refer to the user documentation.

## KORA_Search

KORA_Search is a search library defined in includes/koraSearch.php. It is designed as an all-purpose querying syntax which allows PHP applications to extract data out of a KORA system. An application wishing to use information from a KORA system will include _baseKORAPath/includes/koraSearch.php_. This file will automatically include the files necessary to establish a connection to the database, as well as including the clientUtilities.php file and its set of functions useful in parsing some of the data returned. The KORA_Search function is designed to search a single scheme from a single project with specific criteria for fields in that scheme. If multiple schemes are to be searched, multiple calls to KORA_Search will be needed.

The KORA_Search function takes 6 arguments: A search token, the ID of the project and scheme being searched, a KORA_Clause object representing the search query, a list of the fields to return, and an optional list of result sorting instructions. The exact syntax is as follows:

    $results = KORA_Search($token, $project_id, $scheme_id, $kora_clause,
                       array('fieldToReturn1', 'fieldToReturn2'),
                       array(array('field' => 'field1', 'direction' => SORT_ASC),
                           array('field' => 'field2', 'direction' => SORT_DESC)),
                       $limitStart, $limitNum );

* The token and project/scheme ids are all simple strings (integers are also acceptable for the project/scheme ids). The queryObject is a KORA_Clause object, which will be described below.
* The fifth argument (fields to return) is an array of the names of the controls you want to return. If a record meets the search criteria but does not have a value for a control that is requested, a blank value will be returned. Alternatively, you can supply the keyword 'ALL' to request all fields for a scheme, but PLEASE refrain from using this unless absolutely necessary – it is inefficient, bad practice, and it is essentially always better to individually specify each control you would like returned.
* The sixth argument is an array of associative arrays indicating the sorting instructions. The associative arrays are evaluated in order – that is, in this example, the results would be sorted by field1 ascending, and in the case of a tie the results with the same value for field1 would be sorted by field2 descending. The 'field' element refers to a field name in KORA – this field must be one of the fields requested to be returned in the fifth argument. The 'direction' argument should be a PHP sorting constant – either SORT_ASC or SORT_DESC. Use of any other sorting constants is unsupported and may result in unexpected behavior. WARNING: If you use the 'ALL' case from the previous argument (fields to return), sorting WILL NOT work and the results will be sorted by KIDs.
* The seventh and eighth arguments provide functionality similar functionality to MySQL's LIMIT keyword – that is, they allow only a subset of the matching records to be returned. The seventh argument corresponds to the first record which should be returned, with 0 referring to the first record. The eighth argument corresponds to the maximum number of records to be returned (if there are not enough records to fill this limit, all remaining records will be returned). Specifying 0 for the eighth argument will also return all records at or after the starting point. These arguments default to 0 (that is, to returning all records which match a query), and are optional. The seventh and eighth arguments (their restrictions and defaults) apply to the MPF Search as well.

Any KORA_Search query result will return an array of associative arrays. Each associative array represents a single record. The associative arrays will each have a key corresponding to each field requested to be returned (as previously stated, records that had no value for a field will have a blank value for that key), as well as a set of keys common to all results: 'kid', corresponding to the record's Kora Identifier [KID] - a system-wide unique identifier given to each record) – 'pid' corresponding to the ID of the project the result came from, 'schemeID' corresponding to the ID of the scheme the result came from, and 'linkers', which gives an array of the KIDs of any objects which associate to the record.

The format of the value for returned fields depends on the type of control which that field corresponds to. Some controls, such as the text or list controls, will return a simple string corresponding to the value, while others will return an array of values or an associative array corresponding to specific metadata about the field. When in doubt, do a sample query and analyze the results or check the storedValueToSearchResult function of the control type to which the field corresponds.

## KORA_Clause

While KORA_Search is the function which actually extracts data from KORA, KORA_Clause is the mechanism which allows a programmer to specify which data should be extracted. It allows for the use of boolean keywords to join multiple conditions together. There are three basic ways to create a KORA_Clause object;

    $clause1 = new KORA_Clause($fieldName, $operator, $value) [Logical]
    $clause2 = new KORA_Clause($fieldName, 'IN', array($value1, $value2)) [Logical]
    $clause3 = new KORA_Clause($clause1, $boolean, $clause2) [Boolean]

* $fieldName corresponds to the name of a KORA Control. It can also correspond to the word 'ANY' (in all caps), which will search for a value in all fields in a scheme. Please note that you cannot use the 'ANY' keyword with the 'IN' operator and that in general, it is best to use the 'ANY' keyword only with the 'LIKE' operator. Other operators will not result in errors, but due to the format in which some data is stored internally, the = and != operators may not work entirely as expected.** NOTE: $fieldName must also be contained in the list of fields specified in KORA_Search**. Otherwise your search *may* come up with no results.
* The logical 'IN' syntax works just as 'IN' would work in a MySQL query; simply give a list of the values considered acceptable as an array for the third parameter.
* The boolean syntax accepts either 'AND' or 'OR' (both case-sensitive) as the operator and is used to join multiple clauses together. Thus, complex queries can be built as follows:

       $clause1 = new KORA_Clause('field1', 'LIKE', '%foo%');
       $clause2 = new KORA_Clause('field2', 'LIKE', '%bar%');
       $clause3 = new KORA_Clause($clause1, 'AND', $clause2);
       $clause4 = new KORA_Clause('field3', '=', '2000');
       $clause5 = new KORA_Clause($clause3, 'OR', $clause4);

Thus, a search using clause5 would return results where field3 was equal to 2000 or where both field1 contained 'foo' and field2 contained 'bar'.

Please note that while field names and values are escaped and sanitized when queries are built, operators are of necessity not. Thus, it is critical that **under no circumstances should user input be passed to the operator argument of a KORA_Clause object.** If allowing the user to pick either AND or OR, check their input and use your own hand-specified versions when writing the query. In most other cases there should be no need for a user-specified operator. In any situation, do not directly pass user input to the operator argument.

**NOTE:** Values selected from a list or multi-list control are stored in an html-escaped way, so you must search these fields using html-escaped strings or search will fail for strings with special characters, e.g. <,>,&.

## Reserved Keywords

Any keywords reserved for use in search queries or results, such as 'any', 'all', 'linkers', etc. are prohibited as control names. This list of restricted keywords is kept in includes/includes.php. If you make any modifications to these search libraries, ensure that any additional keywords you create are added to this list.

## RESTful API

The RESTful API (located in api/restful.php) is an API that uses RESTful standard calls to interact with KORA from an external source. It is best practice to use AJAX calls to access the API. The API requires 4 request variables listed below.

* request – Type of API request to execute (get, insert, update, delete)
* pid – ID of the requested project
* sid – ID of the requested scheme
* token – Token key to authenticate access to the project

### GET Specific Options

query - Optional query to limit your returned records (i.e. provide search parameters), if query is not specified it returns all records in this schema Syntax should be like this:
    
    [(]ControlName,MatchOperator,Value[)][,BoolOperator,[[(]ControlName,MatchOperator,Value[)]]...

Here are some formatting examples (using MySQL like syntax for descriptions):

    [simple query to return a single record with KID=XX-XX-XX] 
         query=KID,=,XX-XX-XX 
    [returns records where (Control named FieldName1 is LIKE '%example%') AND (Control named FieldName2 NOT EQUAL 'badname') 
         query=(FieldName1,LIKE,example),and,(FieldName2,!=,badname) 
    [complicated example where ((Control FieldName1 EQUAL 'value1') OR (((FieldName2 EQUAL 'value2') OR (FieldName2 EQUAL 'value2')) AND (FieldName3 LIKE '%value4%))
         query=(FieldName1,eq,value1),or,(((FieldName2,eq,value2),or,(FieldName2,eq,value3)),and,(FieldName3,like,value4))

Explanation of query elements

    ControlName: Name of the Control in Kora Schema
    Value: String to compare to value of Control in Kora Schema
    MatchOperators (case-insensitive): 
         '=','==','eq': control matches exactly value
         '!=','ne': control does not match exactly value
         'like': control contains value
    BoolOperators (case-insensitive):
         '&&','and': clause1 AND clause2 are both true
         '||','or': clause1 OR clause2 is true

Further notes on 'query'

    Note1: You can chain several clauses together at a single nesting level, however see Note2 
         [i.e. (Control1,eq,value1),or,(Control1,eq,value2),or,(Control3,like,value3)...]
    Note2: If you chain several queries at the same level you cannot mix/match and/or or it will error out, because mixing and/ors at the same priority level is ambiguous
         [i.e. This is INVALID (Control1,eq,value1),or,(Control1,eq,value2),and,(Control3,like,value3)...]

* fields- Optional comma-delimited list of Kora Controls to return. If fields is not specified it returns Controls that are set up in Kora flagged as 'Display In Results'

    Example1: ControlName (returns only values for ControlName)
    Example2: ControlName1,ControlName2,ControlName3 (returns values for ControlName1,ControlName2,ControlName3)
    Example3: ALL (special keyword to return all fields in the schema)
    Example4:  (if this field is omitted, it will return the list of fields selected as 'showinsearch' from Kora schema settings

Note: All options for 'fields' interact accordingly with the 'showkid', 'showpid', etc options that follow

* showkid - 'YES' => show 'kid' as field in results | 'NO' => don't show 'kid' as field in results (default: yes)
* showpid - 'YES' => show 'pid' as field in results | 'NO' => don't show 'pid' as field in results (default: no)
* showsid - 'YES' => show 'schemeID' as field in results | 'NO' => don't show 'schemeID' as field in results (default: no)
* showlinkers - 'YES' => show 'linkers' as field in results | 'NO' => don't show 'linkers' as field in results (default: no)
* showsystimestamp - 'YES' => show 'systimestamp' as field in results | 'NO' => don't show 'systimestamp' as field in results (default: no)
* showrecordowner - 'YES' => show 'recordowner' as field in results | 'NO' => don't show 'recordowner' as field in results (default: no)
* sort - Single optional Kora Control to sort by. If not specified, Results will be sorted by KID
  
    Example1: ControlName

* order - If you use sort, you'll also have to use order to pick how to show the sort, forwards or backwards
  
    Example1: SORT_ASC  <- Forwards (A,B,C,...)
    Example2: SORT_DESC <- Backwards (Z,Y,X,...)       

* first - first record you want returned similar to MySQL LIMIT X,Y where 'start' == X
* count - number of record you want returned similar to MySQL LIMIT X,Y where 'count' == Y

### Multiple Project Search

* request - GET
* pids - comma separated PIDs of projects to include in search
* sids - comma separated SIDs of schemes to include in search
* keywords - comma separated search terms
* boolean - AND / OR
* token - a token that is valid for all projects involved in the search

   Example1: restful.php?request=GET&pid=1,2&sid=1,2&keywords=hello,world&boolean=AND&token=1234567

### Grid Output Specific Options

* gr_title - Title of the graph
* gr_pagesize - Number of records per page (default=1)
* gr_theme - Grid theme style (default=dot-luv)
    Master List:(dot-luv,absolute,aristo,black-beauty,blackandred,clean,cupertino,dark-round,duck,excite-bike, flick,overcast,pepper-grinder,purple-haze,redmond,smoothness,start,tiffany,ui-darkness, ui-lightness)

* gr_height - Height of grid in pixels (default=300)
* gr_width - Width of grid in pixels (default=400)
* gr_search - Make the graph searchable (default=No,Yes)

### HTML Output Specific Options

* html_showempty - Show control titles with empty divtags when value == (default: no)

### INSERT / UPDATE Specific Options

* xml - The complete xml for a record that you want to ingest or update
    
    Example1: <?xml version="1.0" encoding="ISO-8859-1"?><ConsistentData/><Record><id>2-9-0</id><systimestamp>2013-04-05T14:55:47-04:00</systimestamp><recordowner>koraadmin</recordowner><Title>Yosemite</Title><Taken>4/5/2000 CE</Taken><Photo originalName="yosemite-stream.jpg">2-9-0-42-yosemite-stream.jpg</Photo><Categories>landscape</Categories><Categories>lake</Categories></Record>

* zipFile - The .zip filepath containing files and images for the record
    
    Example1: FILE_PATH/API_Demo-demo_Scheme-files_1.zip
    Example2: You may also pass the zipfile through the $_FILE stream

### UPDATE / DELETE Specific Options
* rid - Specify the Record ID (RID) to delete
    
    Example1: 1
    Example1: 2A (KORA uses hexadecimal digits, be careful about getting the right RID)
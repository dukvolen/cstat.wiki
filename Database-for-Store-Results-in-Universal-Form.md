# Structure
## Generic Structure of Data
Collections -> [documents] -> param -> value

## Raw Data Structure
Data Structure sent by users to database.
Format of this data is not defined and user can save all data in format "param name"="param value".
"param value" - can be single value or array with any type of data.
"Collection Name" - data name

    //----------------------------------------------------------------
    {
       __id: <_id>,
       'date': <Date Time>,
       'tags':[tags ...],
       'values': [{'param':<value>}, ...] 
    }  
    keys: __id, 'date', 'value'
    //----------------------------------------------------------------

Keys in the structure are usual and related with names.
Field "tags" is used for mark data by special tag (string identifier). It can be used for calculating aggregation data.

## Structured Data

Monthly/Wekly/Daily Collections
"Collection Name" = "Collection"_"Daily/Weekly/Monthly"

    {
       __id:<pname>_<Day/Week_Year/Month_Year>, // Data key
       'date':<Date Time>,                      // Date of data 
       'pname': <String>,                       // Param name
       'value': <value>                         // Param Value: <string>, <numeric>, <array>
    }
    keys: __id, date, pname
    //----------------------------------------------------------------

## Meta Data Structure

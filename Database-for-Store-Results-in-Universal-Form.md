# Structure
## Generic Structure of Data
Collections -> [documents] -> param -> value

## Raw Data Structure
Data Structure sent by users to database
"Collection Name" - data name
----------------------------------------------------------------
    {
       __id: <_id>,
       'date': <Date Time>,
       'tags':[tags ...],
       'values': [{'param':<value>}, ...] 
    }  

keys: __id, 'date', 'value'

//----------------------------------------------------------------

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
//----------------------------------------------------------------
//----------------------------------------------------------------
//----------------------------------------------------------------

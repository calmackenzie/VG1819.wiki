# Unit
## Single Unit Form  
    {     
        "name" : "",  
        "hp" : ,  
        "mv" : ,  
        "in" : ,  
        "cost" : ,  
        "size" : "",   
        "tags" : [ ],  
        "ad" : [ ],  
        "sd" : [ ],  
    }
  
The size attribute is optional. By default it will assign a cube size.  
If however it is inputted and theres anything other than "cube" value, it will assign it as a point.  
  
Tags are also optional, and would be filled in as an array of string values.

ad short for ability description, and is optional. Needs an array of string values.

sd short for status description, and is optional. Needs an array of strings values.

## Multi Unit List Form
    {  
        "units" : [  
            {  
                "name" : "", ...      
            },  
            {  
                "name" : "", ...  
            }, ...  
        ]  
    }  
  
All it is, is an array of Units of the past format.   
This follows the same exact rules as the Unit format.  

## Examples 
Examples and actual unit data are all in ["data/unit/"](https://github.com/calmackenzie/VG1819/tree/master/_Project/data/unit)  
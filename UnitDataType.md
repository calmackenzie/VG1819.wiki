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

## Ability Descriptions
All abilities are generally different. They have whatever pair of Strings or Integers you provide them with. However that's only when being used as an object. You can ofcourse mix and match between the two.    
  
### As a string 
As a single string, example would be the test dummy that has "ad" : ["Heal", ...], this will mean that it'll look up internally if it can find an ability with the same name, and use that. Otherwise, it gets late loaded, and basically waits till that ability gets made THEN makes a copy of it. But that's all internal shenanigens, you only need to know that if you put a skill name here, it'll use that.   
As a side note, make sure you order the units in a way that this ability has been loaded before, as in the Unit that first uses it is higher up in the game unit list than the ones that copy it. this isn't necessary, but makes loading faster.   

### As an Object
As an object, it'll be a literal map of Strings and Integers. but only those two are supported for now.   
All abilities can name whatever as key, and set whatever as value, WITH 2 EXCEPTIONS. 

"filename" : "Heal.txt"  which loads an ability from a filename as defaults, this allows you to just inherit abilities from the same file. 
"basename" : "Heal" which loads an ability the same way if an ability was used as a string instead of an object. This ofcourse allows you to alter the abilities however you want. 
  
  
## Status Descriptions
Status descriptions work as a map, and have no special values to note. They can only be added as objects. Limitation of strings and integers apply for now.   
Data driving will mainly be acheived through JSON files.   
With that we've implemented a parser that handles things.   

## Main idea behind implementation
The idea is to make as extensible, reuse and human readability.  
So it is composed of two main things. A main parser class, and datatypes.  
The main parser class sets things up internally, while datatypes fragment the reading.  
The datatypes act like plug ins, in which they can be connected based on how we want the code to look without repeating any code. And this allows us to pull off lists and similar ideas easily by just connecting the datatypes wherever we want.  

## Datatypes 
Available Datatypes for now:  
- [Unit Data](UnitDataType)  
- [Scenes](SceneDataType)  
- [Game Objects](GameObjectDataType)  
- [Components](ComponentDataType)  

## Attributes
Since all of the JSON files will end up being composed of specific attributes or a compound data type.  
Rules: 
- Keep identifiers always in lower case. 
- Multi-word identifiers? just stick them to the end of each other. no need for an underscore.  
- If an attribute is optional, encapsulate the code with this if statement:   
```
    if (p_jsonfile->find("identifier") != p_jsonfile->end()) {  
        // Code here  
	}  
```
  
What do List:  
- Strings, Ints, Floats, Bools:   
In the respective files like within the component data type, reading such an attribute is as easy as adding the following.  
```
    if (p_jsonfile->find("identifier") != p_jsonfile->end()) {   
		variable = p_jsonfile->operator[]("identifier");  
	}  
```
In files they are represented with: "value" for strings with quotes, everything else purely without quotes. so stuff like bool are just true/false, ints and floats as they are. If they are surrounded by quotes, they'll be treated as strings, and you'll get  errors.   
  
- Static Sized Arrays:  
For example vectors, which will always be composed of x, y and z only. all specific indexes within are treated like the above.  
In the case of vectors, programmatically this is sufficient:   
```
    if (p_jsonfile->find("identifier") != p_jsonfile->end()) {
		vectorVariable = glm::vec3(p_jsonfile->operator[]("identifier")[0], p_jsonfile->operator[]("identifier")[1],   p_jsonfile->operator[]("identifier")[2]);  
	}  
```

- Dynamic Sized Arrays with no child identifiers:  
Add a reference to the son, then iterate from the son's first child, to the end.    
```
    fileSon = p_jsonfile->operator[]("identifier");  
    for (it = fileSon.begin(); it != fileSon.end(); it++)  
        // Code here. Obviously this is pseudo code and missing the iterator class.  
```

- Dynamic Sized Arrays with child identifiers:
Just add a reference to the son and check identifiers within that son.   
``` 
    fileSon = p_jsonfile->operator[]("identifier");   
```

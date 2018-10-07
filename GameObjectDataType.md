# GameObject Data Type
Will hold information to create a game object.    
   
## Form
    {   
        "name" : "string",    
        "filename" : "string",  
        "translate" : [float, float, float],   
        "rotate" : [float, float, float],   
        "scale" : [float, float, float],   
        "components" : [ component, ...],   
    }    
    
## Attributes
name[string optional]: just a name for if we end up giving gameobjects names.   
  
filename[string optional]: The filename of the parent gameobject this gameobject will be based on. This allows gameobjects to be generalized in their own separate class data file, then customized with changes when called through this.   
    
translate, rotate, scale[array(int, 3) optional]: three integers for each representing x, y and z in order.   
   
components[array(component) optional]: a list of component, can add as many components. components follow the forms for component datatype, which doesn't have a set in stone number of variables. To check on how components work and a list of them [then click here](ComponentDataType)  

## Examples
All gameobjects are being stored in ["data/gameobject"](https://github.com/calmackenzie/VG1819/tree/master/_Project/data/gameobject)
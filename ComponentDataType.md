# Component Data Type
The data type is practically for recognizing components.   
There's no fixed form, and attributes differ between one and another.   
  
## Adding more components
To add more components keep the following in mind. All rules in [json-parsing.md](json-parsing.md) code section still applies. Also the ways to load in an attribute.   
  
First thing that should be done, the method for loading the attributes will be in the form of a #include importing the related component and then followed by the method that returns it as a K_Component.  
   
If the component uses a constructor to set things up, make versions of each attribute, and load them in, then write in the new call with the constructor filled in with the attributes as parameters.    
If it's a component that uses public attributes or setters/getters, then create a local variable and use that. Then ofcourse return it.    
   
That method should be added at the bottom under all of the similar methods, and right above the setupComponentMap method.    
   
After your method is complete, look inside the setupComponentMap method.     
You should follow the same form. Keep the identifying string in lowercase. and voila! you can now load in an extra component!   
   
## Changing a component method
Just look for the component method, and make sure any change done fits in with how attributes should be loaded from [json-parsing.md](json-parsing.md)  
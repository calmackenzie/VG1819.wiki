DragNDrop is a subclass of ClickableUI  
It provides a drag and drop functionality on to a 2D gameobject.   
It also provides the option to set "backtoorigin" boolean attribute.   
Once set, onDrop will automatically return the gameObject to original position.     
   
To extend the functionality:   
- inherit DragNDrop  
- Override onDrop() to apply something once the object is dropped  
  
Do note: 
- If you override start(), update() or any other method, be sure to call them inside your own new overridden methods (i.e. DragNDrop::start())   
- You can also call onDrop() within your overridden method to add the "Go back to origin" functionality
  
V1  
- First click will activate drag. 
- The object will move around following the mouse.
- The object would only drop once a second click occurs. 
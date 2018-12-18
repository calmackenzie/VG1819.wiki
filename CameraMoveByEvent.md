The component adds an event listener to Move_Camera event type.   
  
The Event should hold 3 attributes:   
- FOV : for zoom control  
- x : x axis  
- z : z axis  
  
The event will be set during start() and onEnabled()  
The event will be removed during ~CameraMoveByEvent() and onDisabled()  
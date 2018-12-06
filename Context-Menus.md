# Context Menus

## How To
1. Create an empty game object.
2. Add a ClickableUI component to the game object.
   - It's important to define your own ClickableUI extension here. For example, the ClickableCard's constructor includes building a context menu game object and component to be saved in the clickable as a member context. The ClickableCard overrides the ClickableUI onHover and onHoverEnd to enable and disable the context object.
   - The position and behaviour of the context menu is handled in the ClickableUI extension in order to easily access the Clickable object's position to translate the context menu to the intended position. Note that using the cursor's position is also a good way to place the context menu before you enable it.

## Important Note
Context menus do not handle their own transforms. It's up to the object's clickable extension to decide how the positioning of the context menu is handled.

Extending ContextMenus to make prebuilt objectswith already defined inner element behaviour is recommended
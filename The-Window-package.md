# What it does

The window package provides an easy and fast way to create a pygame window and to check for events.  

To create a working window, the user need to create an instance of the ```Window``` class. To controll its events one must instance the ```WindowEvent``` class.  
The user may then use the ```eventsCheck``` method to check for window events.  
After all this is set, the window must be updated to keep showing frames. This can be done by using the ```update``` method.  
Pygame module must be initiated by using the ```init``` method.

# Example of a window creation
```
pygame.init()

# create Window and WindowEvent instances
root = Window((800,600), 60, "My first window")
events = WindowEvent()

# mainloop
while events.getEvent("windowState"):
    
    # check for events
    events.eventsCheck()

    # tick the window
    root.tick()

    # fill the canvas with white
    root.fill("white")

    # update the window
    root.update()

pygame.quit()

```

# Checking for window events

In the ```WindowEvent``` class the ```eventsCheck``` method can get the state of some of the most important window events in pygame.  
By using the ```getEvent``` method, one can get a specific event at a time.  

# Available events

Event         | Meaning
--------------|----------------------------------------------------------
windowState   | Whether the window is running or a user asked to close it
windowResize  | Stands for a window resize request by the user
windowSize    | The current window size
mouseButtons  | A list with all the values from the clicked mouse buttons
mouseUp       | A list with all the values from the released mouse buttons
mousePos      | The current position of the mouse pointer
mouseClicking | A list that contains the current state of all mouse buttons
keyText       | A decoded string of all the text keys being pressed currently
keyRETURN     | The current value on the RETURN key
keyBACKSPACE  | The current value on the BACKSPACE key


# The Window class

This class, when instanced, allows the creation of an object that will aid in the management of a pygame window.

## Attributes

* size (tuple): the size of the window
* FPS (int): the frames that will be rendered per second
* title (str): the title of the window
* screenSize (tuple): size of the user's display (for resizing purposes)
* isFullscreen (bool): whether the window is in fullscreen mode or not
* canvas (Surface): the surface where to draw the pygame elements on

## Methods

### \_\_init\_\_  
  
**Signature:**  
  
>```__init__(self,size: tuple, fps: int, title: str = "App") -> None```  
  
**Description:**  
  
>The constructor of the class Window  
  
**Arguments:**  
  
>```size```: the dimensions of the canvas to be created as an attribute  
>```fps```: the tick rate on which iteration is going to be ran  
>  
  
  
### resize  
  
**Signature:**  
  
>```resize(self, size: tuple)```  
  
**Description:**  
  
>Resizes the window  
>  
  
**Arguments:**  
  
>```size```: the new size of the window  
>  
  
  
### setTitle  
  
**Signature:**  
  
>```setTitle(self, title: str)```  
  
**Description:**  
  
>Defines a new title for the window  
>  
  
**Arguments:**  
  
>```title```: thge new title for the window  
>  
  
  
### blit  
  
**Signature:**  
  
>```blit(self, surface: Surface, pos:tuple)```  
  
**Description:**  
  
>Draws the surface on the canvasParameters----------surface : Surfacethe surface to draw on the canvaspos : tuplethe position where to draw the surface  
  
  
### tick  
  
**Signature:**  
  
>```tick(self) -> None```  
  
**Description:**  
  
>Adjusts the tick rate of the mainloop  
  
  
### update  
  
**Signature:**  
  
>```update(self) -> None```  
  
**Description:**  
  
>Updates the display  
  
  
### fill  
  
**Signature:**  
  
>```fill(self, color: tuple) -> None```  
  
**Description:**  
  
>Fills the canvas with the given color argument  
  
**Arguments:**  
  
>```color```: the RGB type color  
>  
  
  
# The WindowEvent class

The pygame window has a huge number of events that can be used to trigger some actions. This class can be instanced to create a helpfull object that can controll some basic events.

## Attributes

* events (dict): a dictionary with the available and supported events

## Methods

### \_\_init\_\_  
  
**Signature:**  
  
>```__init__(self)```  
  
**Description:**  
  
>Constructor of the class WindowEvent  
>An object of this type can be used to analyze some events in a pygame window  
>  
  
  
### resetEvents  
  
**Signature:**  
  
>```resetEvents(self)```  
  
**Description:**  
  
>Sets all the events to their base state  
  
  
### getEvent  
  
**Signature:**  
  
>```getEvent(self, event: str)```  
  
**Description:**  
  
>Access the attribute events  
>  
  
**Returns:**  
  
>the events attribute
  
  
  
### eventsCheck  
  
**Signature:**  
  
>```eventsCheck(self)```  
  
**Description:**  
  
>Checks for each event there is on the display  
>  
  
**Returns:**  
  
>a tuple object with all the values of the checked events
  
  
  

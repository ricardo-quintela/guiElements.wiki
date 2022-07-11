# What it does

This package adds a variety of inputs such as buttons, drop down menus and text inputs.

# Available inputs

* Button - A standart button input that can be associated with a function/method to execute instructions  
* Drop Down Menu - Right click menu that can contain a list of buttons  
* Text input - A text box that the user can write on  
* Color Picker - A color selector with a small variety of colors to pick  
* Label - A place to display text  
(all these inputs have ways to change their behaviour during code execution)

# The Button class

A button is a window object that can be clicked with the mouse  

## Attributes

* text (str): the text to show on the button
* color (tuple): the color of the button
* pos (tuple): the position of the button
* event (callable): the function to associate with the button
* textColor (tuple): the color of the text of the button
* index (int): the index of the button
* active (bool): whether the button can be clicked or not
* label (Label): contains the text to display in the button
* size (tuple): the size of the button (w, l)
* hitbox (Rect): used to handle collision detection with other elements
* clicked (bool): whether the button is being clicked or not

## Methods

### \_\_init\_\_  
  
**Signature:**  
  
>```__init__(self, text: str, color: tuple, pos:tuple = (0,0), event = None,                 textSize: int = 15, textColor:tuple = (255,255,255), index: int = 0, active: bool = True)```  
  
**Description:**  
  
>Constructor of the class Button  
>A button is a window object that can be clicked with the mouse  
>  
>The object can be associated with a function so that when the user clicks, the function is called  
>The event attribute can be used to store a function to later execute. The function can alsobe associated with the setEvent method  
>  
>To add args to the stored function a anonymous function can be used (lambda)  
  
**Arguments:**  
  
>```text```: the text to show on the button  
>```color```: the color of the button  
>```pos```: the position of the button  
>```event```: the function to associate with the button  
>```textColor```: the color of the text of the button  
>```index```: the index of the button  
>```active```: whether the button is clickable or not  
>  
  
  
### setWidth  
  
**Signature:**  
  
>```setWidth(self, width: int)```  
  
**Description:**  
  
>Defines a new width for the button box  
>  
  
**Arguments:**  
  
>```width```: the new width of the button  
>  
  
  
### setPos  
  
**Signature:**  
  
>```setPos(self, pos: tuple)```  
  
**Description:**  
  
>Define the position of the button  
>  
  
**Arguments:**  
  
>```pos```: the new position og the button  
>  
  
  
### activate  
  
**Signature:**  
  
>```activate(self, textColor)```  
  
**Description:**  
  
>Activates the button  
>  
  
**Arguments:**  
  
>```textColor```: the color of the text  
>  
  
  
### deactivate  
  
**Signature:**  
  
>```deactivate(self, textColor)```  
  
**Description:**  
  
>Deactivates the button  
>  
  
**Arguments:**  
  
>```textColor```: the color of the text  
>  
  
  
### draw  
  
**Signature:**  
  
>```draw(self, color: tuple)```  
  
**Description:**  
  
>Draws the button in the given color  
>  
  
**Arguments:**  
  
>```color```: the color of the button  
>  
  
  
### blit  
  
**Signature:**  
  
>```blit(self, canvas:Surface)```  
  
**Description:**  
  
>Draw the button on the given surface  
>  
  
**Arguments:**  
  
>```canvas```: the surface where the button will be drawn  
>  
  
  
### getClick  
  
**Signature:**  
  
>```getClick(self)```  
  
**Description:**  
  
>Access the clicked attribute of the button  
  
  
### setEvent  
  
**Signature:**  
  
>```setEvent(self, event)```  
  
**Description:**  
  
>Define the event function  
>  
  
**Arguments:**  
  
>```event```: the event function  
>  
  
  
### setText  
  
**Signature:**  
  
>```setText(self, text: str)```  
  
**Description:**  
  
>Set the text of the button  
>  
  
**Arguments:**  
  
>```text```: the new text to set on the button  
>  
  
  
### hoverColor  
  
**Signature:**  
  
>```hoverColor(self)```  
  
**Description:**  
  
>Draws the button in brighter color  
>  
  
  
### isHovered  
  
**Signature:**  
  
>```isHovered(self, mousePos: tuple)```  
  
**Description:**  
  
>Know if the button is being hovered  
>  
  
**Arguments:**  
  
>```mousePos```: the position of the mouse  
>  
  
**Returns:**  
  
>True if is hovered; False otherwise
  
  
  
### clickEvent  
  
**Signature:**  
  
>```clickEvent(self, mousePos:tuple, click: bool)```  
  
**Description:**  
  
>Run the event attribute function with the given arguments  
>Only works if it's active (clickable)  
>  
  
**Arguments:**  
  
>```mousePos```: the position of the mouse pointer  
>```click```: the state of the wanted mouse button  
>  
  
  
# The Label class

A Label is a text display that can be customized

## Attributes

* text (str): the text to display
* color (tuple): the color of the text
* fontSize (int): the size of the text
* size (tuple): the size of the label
* surface (Surface): the surface where to draw the text on

## Methods

### \_\_init\_\_  
  
**Signature:**  
  
>```__init__(self, text: str, color: tuple, fontSize: int, bold: bool = False, italic: bool = False) -> None```  
  
**Description:**  
  
>Constructor of the class Label  
>  
  
**Arguments:**  
  
>```text```: the text that will show up on the label  
>```color```: the color of the text on the label  
>```fontSize```: the size of the text of the label  
>```bold```: whether the text is in bold or not  
>```italic```: whether the text is in italic or not  
>  
  
  
### setText  
  
**Signature:**  
  
>```setText(self, text: str, textColor: tuple)```  
  
**Description:**  
  
>Sets the label text to a new text  
  
**Arguments:**  
  
>```text```: the new text of the label  
>  
  
  
### blit  
  
**Signature:**  
  
>```blit(self, canvas: Surface, pos: tuple)```  
  
**Description:**  
  
>Draws the label on a given surface  
  
**Arguments:**  
  
>```canvas```: the surface to draw the label in  
>```pos```: the position to draw the label in  
>  
  
  

# The DropDownMenu class

A drop down menu is a set of buttons put together that is activated and shown by an event.

## Attributes

* options (list): a list with the buttons of the menu
* dimensions (tuple): the size of the menu
* pos (tuple): the position of the menu
* isActive (bool): whether the button is active (clickable or not)
* surface (Surface): the surface where to draw the button on

## Methods

### \_\_init\_\_  
  
**Signature:**  
  
>```__init__(self, options: list)```  
  
**Description:**  
  
>Constructor of the class FastMenu  
>  
  
**Arguments:**  
  
>```options```: the buttons of the menu  
>  
  
  
### setDimensions  
  
**Signature:**  
  
>```setDimensions(self)```  
  
**Description:**  
  
>Changes the dimensions of the text input and its buttons  
  
  
### draw  
  
**Signature:**  
  
>```draw(self)```  
  
**Description:**  
  
>Draw all the buttons in the surface  
>  
  
  
### activate  
  
**Signature:**  
  
>```activate(self, pos: tuple)```  
  
**Description:**  
  
>Activates the menuParameters----------pos : tuplethe new position of the fast menu  
  
  
### deactivate  
  
**Signature:**  
  
>```deactivate(self)```  
  
**Description:**  
  
>Deactivates the menu  
  
  
### getClick  
  
**Signature:**  
  
>```getClick(self, index: int)```  
  
**Description:**  
  
>Access the click attribute of a button on the menu  
>  
  
**Arguments:**  
  
>```index```: the index of the button of the menu  
>  
  
  
### blit  
  
**Signature:**  
  
>```blit(self, canvas: Surface)```  
  
**Description:**  
  
>Draws the surface on the given canvas  
>Updates the menu pos attribute  
>  
  
**Arguments:**  
  
>```canvas```: the surface on which to draw the menu  
>  
  
  
### addOption  
  
**Signature:**  
  
>```addOption(self, option: Button)```  
  
**Description:**  
  
>Adds an option to the menu  
>  
  
**Arguments:**  
  
>```option```: the option to be added  
>  
  
  
### removeOption  
  
**Signature:**  
  
>```removeOption(self, index: int)```  
  
**Description:**  
  
>Removes an option on the given index  
>  
  
**Arguments:**  
  
>```index```: the index of the option to be removed  
>  
  
  
### clickEvent  
  
**Signature:**  
  
>```clickEvent(self, mousePos: tuple, click: bool)```  
  
**Description:**  
  
>Runs all the buttons and draws them on the surface  
>  
  
**Arguments:**  
  
>```mousePos```: the position of the canvas where to draw the menu  
>```click```: the button of the mouse that was clicked  
>  
  
  
# The ColorPicker class

A color picker is an iterface with a colorbar that can be clicked, when clicked, that color will be returned in a tuple.

## Attributes

* color (tuple): the color of the background of the color picker
* pos (tuple): the position of the color picker
* size (tuple): the size of the color picker
* surface (Surface): the surface where to draw the color picker on
* hitbox (Rect): the Rect object used to detect collisions on the colorbar
* canvas (Surface): the colorbar where to draw the set of colors
* select (Button): the button to select the color
* selectedColor (tuple): the current selected color

## Methods

### \_\_init\_\_  
  
**Signature:**  
  
>```__init__(self, color: tuple, pos: tuple = (0,0), size: tuple = (404, 60))```  
  
**Description:**  
  
>The constructor of the class ColorPicker  
>  
  
**Arguments:**  
  
>```color```: the color of the background of the color picker  
>```pos```: the position of the color picker  
>```size```: the size of the color picker  
>  
  
  
### setPos  
  
**Signature:**  
  
>```setPos(self, pos: tuple)```  
  
**Description:**  
  
>Define the position of the color picker  
>  
  
**Arguments:**  
  
>```pos```: the new position  
>  
  
  
### checkHitbox  
  
**Signature:**  
  
>```checkHitbox(self, mousePos: tuple, mouseClick: bool)```  
  
**Description:**  
  
>Set the selected color with a mouse input  
  
**Arguments:**  
  
>```mousePos```: the position of the mouse on screen  
>```mouseClick```: whether the mouse is clicked or not  
>  
  
  
### getColor  
  
**Signature:**  
  
>```getColor(self) -> tuple```  
  
**Description:**  
  
>Select the color  
>  
  
**Returns:**  
  
>the color
  
  
  
### drawCanvas  
  
**Signature:**  
  
>```drawCanvas(self)```  
  
**Description:**  
  
>Draw all the colors in the canvas  
>  
  
  
### draw  
  
**Signature:**  
  
>```draw(self)```  
  
**Description:**  
  
>Draw a rainbow like area for picking colors  
>  
  
  
### blit  
  
**Signature:**  
  
>```blit(self, canvas: Surface, mousePos: tuple, click: bool)```  
  
**Description:**  
  
>Draw the color picker on the giver surface  
>  
  
**Arguments:**  
  
>```canvas```: the surface to draw the color picker in  
>```mousePos```: the position of the mouse on screen  
>```click```: if the mouse is being clicked or not  
>  
  
  
# The TextInput class

A text input is an interface that can show characters being typed by the user. The text will be returned once the RETURN key is pressed.

## Attributes

* pos (tuple): the position of the text input
* color (tuple): the color of the text input box
* textColor (tuple): the base color of the text
* name (str): the text to start the text input with
* index (int): the identifier of the text input so that multiple can be managed at once
* isActive (bool): whether the text input is visible and detects inputs or is disabled
* text (str): the current text on the text input
* label (Label): the Label object that displays the text
* startLabel (Label): the label with the start text
* startColor (tuple): the color of the start label
* surface (Surface): the surface where to draw the text input on
* size (tuple): the size of the text input

## Methods

### \_\_init\_\_  
  
**Signature:**  
  
>```__init__(self, pos: tuple, color: tuple, name:str = "", textColor: tuple = (255,255,255))```  
  
**Description:**  
  
>Constructor of the class TextInput  
>  
  
**Arguments:**  
  
>```pos```: the position of the input on the screen  
>```color```: the color of the input box  
>```textColor```: the color of the written text  
>```name```: the text to start the text input with  
>  
  
  
### activate  
  
**Signature:**  
  
>```activate(self, pos:tuple)```  
  
**Description:**  
  
>Activate text input  
  
**Arguments:**  
  
>```pos```: the new postition of the text input  
>  
  
  
### deactivate  
  
**Signature:**  
  
>```deactivate(self)```  
  
**Description:**  
  
>Deactivate text input  
  
  
### setIndex  
  
**Signature:**  
  
>```setIndex(self, index: int)```  
  
**Description:**  
  
>Define the index attribute  
>  
  
**Arguments:**  
  
>```index```: the new index  
>  
  
  
### setPos  
  
**Signature:**  
  
>```setPos(self, pos)```  
  
**Description:**  
  
>Define the position of the text input box  
>  
  
**Arguments:**  
  
>```pos```: the new position of the text input box  
>  
  
  
### setText  
  
**Signature:**  
  
>```setText(self, text: str)```  
  
**Description:**  
  
>Sets the active text in the text input  
>  
  
**Arguments:**  
  
>```text```: the text to show in the textInput  
>  
  
  
### setName  
  
**Signature:**  
  
>```setName(self, name: str)```  
  
**Description:**  
  
>Sets a new name for the Text input box  
>  
  
**Arguments:**  
  
>```name```: the new name of the text input box  
>  
  
  
### reset  
  
**Signature:**  
  
>```reset(self)```  
  
**Description:**  
  
>Resets the text attribute  
  
  
### addChar  
  
**Signature:**  
  
>```addChar(self, char: str, backspace: bool)```  
  
**Description:**  
  
>Adds text to the label  
>  
  
**Arguments:**  
  
>```char```: the character or string to add to the text  
>```backspace```: whether backspace is pressed or not  
>  
  
  
### draw  
  
**Signature:**  
  
>```draw(self)```  
  
**Description:**  
  
>Draws the label in a surface  
  
  
### clearText  
  
**Signature:**  
  
>```clearText(self)```  
  
**Description:**  
  
>Clears the text in the text input  
  
  
### getText  
  
**Signature:**  
  
>```getText(self) -> str```  
  
**Description:**  
  
>Access the text in the label  
>  
  
**Returns:**  
  
>the text if its length is > than 0, None otherwise
  
  
  
### blit  
  
**Signature:**  
  
>```blit(self, canvas: Surface)```  
  
**Description:**  
  
>Draw the label on the given surface  
  
**Arguments:**  
  
>```canvas```: the surface where the label with be drawn  
>  
  
  

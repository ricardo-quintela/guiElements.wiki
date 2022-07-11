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

text (str): the text to display
color (tuple): the color of the text
fontSize (int): the size of the text
size (tuple): the size of the label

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
  
  


## Methods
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

### __init__

**Signature:**  

```__init__(self, text: str, color: tuple, pos:tuple = (0,0), event = None, textSize: int = 15, textColor:tuple = (255,255,255), index: int = 0, active: bool = True) -> None```  

**Description:**  

Constructor of the class Button  
A button is a window object that can be clicked with the mouse  

The object can be associated with a function so that when the user clicks, the function is called  
The event attribute can be used to store a function to later execute. The function can also be associated with the setEvent method  

To add args to the stored function a anonymous function can be used (lambda)

**Arguments:**  

* `text (str)`: the text to show on the button  
* `color (tuple)`: the color of the button  
* `pos (tuple)`: the position of the button  
* `event (callable)`: the function to associate with the button  
* `textColor (tuple)`: the color of the text of the button  
* `index (int)`: the index of the button  
* `active (bool)`: whether the button is clickable or not  

### setWidth

**Signature:**  

```setWidth(self, width: int) -> None```

**Description:**  

Defines a new width for the button box  

**Arguments:**  

`width (int)`: the new width of the button

### setPos

**Signature:**  

```setPos(self, pos: tuple) -> None```

**Description:**  

Define the position of the button  

**Arguments:**  

`pos (tuple)`: the new position og the button

### getClick

**Signature:**  

```getClick(self) -> bool```

**Description:**  

Access the clicked attribute of the button  

**Returns:**  

```True``` - if the button is being clicked  
```False``` - otherwise

### setEvent

**Signature:**  

```setEvent(self, event) -> None```

**Description:**  

Define the event function to be executed on click  

**Arguments:**  

`event (callable)`: the event function  

### setText

**Signature:**  

```setText(self, text: str) -> None```

**Description:**  

Set the text of the button  

**Arguments:**  

`text (str)`: the new text to set on the button

### activate

**Signature:**  

```activate(self, textColor) -> None```

**Description:**  

Activates the button making it clickable and giving it a new color  

**Arguments:**  

`textColor (tuple)`: the color of the text

### deactivate

**Signature:**  

```deactivate(self, textColor) -> None```

**Description:**  

Deactivates the button  

**Arguments:**  

`textColor (tuple)`: the color of the text

### draw

**Signature:**  

```draw(self, color: tuple) -> None```

**Description:**  

Draws the button in the given color  

**Arguments:**  

`color (tuple)`: the color of the button

### blit

**Signature:**  

```blit(self, canvas:Surface) -> None```

**Description:**  

Draw the button on the given surface  

**Arguments:**  

`canvas (Surface)`: the surface where the button will be drawn

### hoverColor

**Signature:**  

```hoverColor(self) -> None```

**Description:**  

Draws the button in a brighter color  

### isHovered

**Signature:**  

```isHovered(self, mousePos: tuple) -> bool```

**Description:**  

Check if the button is being hovered  

**Arguments:**  

`mousePos (tuple)`: the position of the mouse

**Returns:**  

```True``` - if its being hovered
```False``` - otherwise

### clickEvent

**Signature:**  

```clickEvent(self, mousePos:tuple, click: bool) -> None```

**Description:**  

Run the event attribute's function with the given arguments  
Only works if it's active (clickable)  

**Arguments:**  

`mousePos (tuple)`: the position of the mouse pointer
`click (bool)`: the state of the wanted mouse button
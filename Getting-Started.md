<br>

The application resides in the piplada repository as "piplada.py". You only need to work with this file.
<br>
## Version 1.0.2 beta release

<br>

The main window consists of a command row, a show pointer radio button, command edit buttons - add entry, delete entry and delete all, a command window, a configuration window, and a generate button. 

**NOTE:** Newer versions may have some UI changes which may not be reflected here instantly.

<img align="right" src="https://github.com/aviral36/piplada/blob/master/wiki/window_1.PNG">


#### Command Row

The command row has two input fields. The option menu lists out two options - "Move" and "Rotate", followed by an entry box to input a numeric value. <br>
The **Move** option moves the pointer in the direction it points, by the number of pixels specified by numeric value. Initially, the pointer is aligned horizontally. <br>
The **Rotate** option rotates the pointer in anti-clockwise direction, by degrees specified by the numeric value. <br>
The numeric value you enter specifies the units to move forward (in case of "Move"), and degrees to rotate anti-clockwise ("in case of "Rotate").
<br>
> **For example:**<br>
> ```python 
> Move pointer 200 
>``` 
> moves pointer 200 in the direction it faces.<br>
>
> ```python
> Rotate pointer 90
>```
>rotates pointer 90 degrees anti-clockwise. <br> This means if the pointer was facing x-axis, it now faces the positive y-axis.

#### Show pointer Button

The show pointer radio button tells whether the arrow will be visible on canvas or hidden. By default, the arrow is hidden. Any update to the pointer status will be reflected on the configuration window at the bottom of the screen.

#### Add Entry Button

The add entry button adds the command row into the code-base. Any changes will be reflected on the command window displayed below this button. You will need to use this button every time you want to add a move in your fractal motion data.

#### Remove Entry Button

The remove entry button removes the most recent move fed into the motion information while keeping the rest intact. For instance, if the board has motion information: 

```python
Move pointer 100 pixels forward
Rotate pointer 120 degrees
Move pointer 100 pixels forward 
```

Using the Remove Entry button yields:

```python
Move pointer 100 pixels forward
Rotate pointer 120 degrees 
```

as the resulting move information.

#### Command Window

Command window

#### Configuration Window
 
a config window

#### Generate Button

generate button.

 
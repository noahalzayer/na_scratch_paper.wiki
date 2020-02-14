#### Already know the tool and just jumping back here for reference on the input widgets? If so, you might want to check out Script Markup Quick-Reference in the Help menu. It has quick help topics and code snippets that copied in as templates when marking up a script.
<img src="https://user-images.githubusercontent.com/32425349/74122327-9753c200-4b7f-11ea-88f6-087412aa46b1.png" alt="image" width="200"/>


# Jump To
- [stretch](#stretch-no-return-value)
- [spacer](#spacer-no-return-value)
- [separator](#separator-no-return-value)
- [lineedit](#lineedit-string-or-eval-return)
- [cmdlineedit](#cmdlineedit-string-or-eval-return)
- [browse](#browse-string)
- [selection](#selection-stringmaya-only)
- [selectionmulti](#selectionmulti-list-of-stringsmaya-only)
- [pynode](#pynode-pynodemaya-only)
- [pynodemulti](#pynodemulti-list-of-pynodesmaya-only)
- [intspinner](#intspinner-int)
- [floatspinner](#floatspinner--float)
- [check](#check-bool)

<p>&nbsp;</p>

# Classes

## stretch (No Return Value)
A stretchy QSpacerItem
###
```python
{'type': 'stretch', 'toolTip': 'Stretch Widget', 'share': False}
```
### Required:
 - **None**

### Optional:
 - **share (bool):** If True, the next widget will share a row with this widget.

 - **toolTip (str):**  A short piece of text to remind the user of the widget's function when hovered over with the mouse.


<p>&nbsp;</p>

## spacer (No Return Value)
A fixed QSpacerItem
###
```python
{'type': 'spacer', 'toolTip': 'This is a tip', 'share': False, 'size': 50}
```
### Required:
 - **size (int):**  Pixel size of the spacer. Horizontal if shared with another widget, vertical if not.

### Optional:
 - **share (bool):** If True, the next widget will share a row with this widget.

 - **toolTip (str):**  A short piece of text to remind the user of the widget's function when hovered over with the mouse.


<p>&nbsp;</p>

## separator (No Return Value)
A separating line (using QFrame)
###
```python
{'type': 'separator', 'toolTip': 'This is a tip', 'share': False, 'vertical': ''}
```
### Required:
 - **None**

### Optional:
 - **share (bool):** If True, the next widget will share a row with this widget.

 - **toolTip (str):**  A short piece of text to remind the user of the widget's function when hovered over with the mouse.

 - **vertical (bool):** If True, the spacer will be vertical. Defaults to horizontal.


<p>&nbsp;</p>

## lineEdit (string or eval return)

A Regular QLineEdit with an optional label

<img src="https://user-images.githubusercontent.com/32425349/74316650-cceadd80-4d2e-11ea-9db8-9e29b375a631.png" alt="image" width="600"/>

###
```python
{'type': 'lineEdit', 'label': 'Line Edit:', 'toolTip': 'This is a tip', 'color': [10, 20, 30], 'share': False, 'save': False, 'text': '', 'placeholderText': 'Placeholder', 'eval': False, 'errorIfEmpty': False}
```

### Required:
 - **None**

### Optional:
- **color (list):** RGB values for the widget.

 - **errorIfEmpty (bool):** If True, when reading the values for the widget, the tool will raise an error if empty.

 - **eval (bool):** If true, the tool will run eval on the widget when reading. This is useful for setting of different variable types other than strings.

 - **label (str):** Label for the widget.

 - **placeholderText (str):** Makes the line edit display a grayed-out placeholder text as long as the line edit is empty

 - **save (bool):** If True, the value set in the widget when the window is closed will be saved to preferences to be loaded as a default value the next time the tool opens.

 - **share (bool):** If True, the next widget will share a row with this widget.

 - **text (str):** Text to pre-fill in the line edit with a default value.

 - **toolTip (str):**  A short piece of text to remind the user of the widget's function when hovered over with the mouse.

<p>&nbsp;</p>

## cmdLineEdit (string or eval return)
A LineEdit with a button to run a command and fill the lineEdit with the return value

<img src="https://user-images.githubusercontent.com/32425349/74316682-d96f3600-4d2e-11ea-8a18-6cb61b52e4c4.png" alt="image" width="600"/>

###
```python
{'type': 'cmdLineEdit', 'label': 'Cmd Line Edit:', 'toolTip': 'This is a tip', 'color': [10, 20, 30], 'share': False, 'save': False, 'text': '', 'placeholderText': 'Placeholder', 'eval': False, 'errorIfEmpty': False, 'buttonCommand': None, 'buttonLabel': 'Run', 'buttonToolTip': 'Run the command and return the value'}
```

### Required:
 - **None**

### Optional:
 - **buttonCommand (function or other callable):** The command you wish to run to fill the lineEdit. The command needs to return a string value to fill the field.

 - **buttonLabel (str):** The Label for the command button.

 - **buttonToolTip (str):** A tool tip for the command button.

 - **color (list):** RGB values for the widget.

 - **errorIfEmpty (bool):** If True, when reading the values for the widget, the tool will raise an error if empty.

 - **eval (bool):** If true, the tool will run eval on the widget when reading. This is useful for setting of different variable types other than strings.

 - **label (str):** Label for the widget.

 - **placeholderText (str):** Makes the line edit display a grayed-out placeholder text as long as the line edit is empty

 - **save (bool):** If True, the value set in the widget when the window is closed will be saved to preferences to be loaded as a default value the next time the tool opens.

 - **share (bool):** If True, the next widget will share a row with this widget.

 - **text (str):** Text to pre-fill in the line edit with a default value.

 - **toolTip (str):**  A short piece of text to remind the user of the widget's function when hovered over with the mouse.

<p>&nbsp;</p>

## browse (string)
A cmdLineEdit with a the command set to bring up a browser dialog to fill the lineEdit

<img src="https://user-images.githubusercontent.com/32425349/74316703-e2600780-4d2e-11ea-8679-bd35372a7a9a.png" alt="image" width="600"/>

###
```python
{'type': 'browse', 'label': 'Browse:', 'toolTip': 'This is a tip', 'color': [10, 20, 30], 'share': False, 'save': False, 'text': '', 'placeholderText': 'Placeholder', 'errorIfEmpty': False, 'buttonLabel': 'Browse', 'buttonToolTip': 'Browse for a path', 'caption': 'Select File', 'filter': '*.*', 'fileMode': 'ExistingFile', 'directory': 'C:/'}
```

### Required:
 - **None**

### Optional:
 - **buttonLabel (str):** The Label for the command button.

 - **buttonToolTip (str):** A tool tip for the command button.

 - **caption (str):** Title caption for the File Dialog.

 - **color (list):** RGB values for the widget.

 - **directory (str):** Starting Directory for the File Dialog

 - **errorIfEmpty (bool):** If True, when reading the values for the widget, the tool will raise an error if empty.

 - **fileMode (str):** Sets the fileMode value in the file dialog. Accepted values are 'AnyFile', 'ExistingFile', 'DirectoryOnly', 'ExistingFiles', or 'Directory'

 - **filter (str):** Sets the filter value in the file dialog. For more info, see filters the PySide2 documentation for QFileDialog.

 - **label (str):** Label for the widget.

 - **placeholderText (str):** Makes the line edit display a grayed-out placeholder text as long as the line edit is empty

 - **save (bool):** If True, the value set in the widget when the window is closed will be saved to preferences to be loaded as a default value the next time the tool opens.

 - **share (bool):** If True, the next widget will share a row with this widget.

 - **text (str):** Text to pre-fill in the line edit with a default value.

 - **toolTip (str):**  A short piece of text to remind the user of the widget's function when hovered over with the mouse.

<p>&nbsp;</p>

## selection (string)(Maya Only)
A cmdLineEdit with a button to get a single selection and set the text

<img src="https://user-images.githubusercontent.com/32425349/74316716-eb50d900-4d2e-11ea-913c-2183dd52cb6c.png" alt="image" width="600"/>

###
```python
{'type': 'selection', 'label': 'Selection:', 'toolTip': 'This is a tip', 'color': [10, 20, 30], 'share': False, 'save': False, 'text': '', 'placeholderText': 'Placeholder', 'errorIfEmpty': False, 'buttonLabel': ' > ', 'buttonToolTip': 'Get Selection', 'checkExisting': False}
```

### Required:
 - **None**
##
### Optional:
 - **buttonLabel (str):** The Label for the command button.

 - **buttonToolTip (str):** A tool tip for the command button.

 - **checkExisting (bool):** If True, when reading values, (or pre-setting from the "text" or "save" setting) the tool will run a check to see if the node exists in your Maya scene.

 - **color (list):** RGB values for the widget.

 - **errorIfEmpty (bool):** If True, when reading the values for the widget, the tool will raise an error if empty.

 - **label (str):** Label for the widget.

 - **placeHolderText (str):**  Makes the line edit display a grayed-out placeholder text as long as the line edit is empty

 - **save (bool):** If True, the value set in the widget when the window is closed will be saved to preferences to be loaded as a default value the next time the tool opens.

 - **share (bool):** If True, the next widget will share a row with this widget.

 - **text (str):** Text to pre-fill in the line edit with a default value.

 - **toolTip (str):**  A short piece of text to remind the user of the widget's function when hovered over with the mouse.

<p>&nbsp;</p>

## selectionMulti (list of strings)(Maya Only)
A cmdLineEdit with a button to get all selected items and set the text

<img src="https://user-images.githubusercontent.com/32425349/74316745-fc99e580-4d2e-11ea-948d-bf2ad91601ad.png" alt="image" width="600"/>

###
```python
{'type': 'selectionMulti', 'label': 'SelectionMulti:', 'toolTip': 'This is a tip', 'color': [10, 20, 30], 'share': False, 'save': False, 'text': '', 'placeholderText': 'Placeholder', 'errorIfEmpty': False, 'buttonLabel': ' > ', 'buttonToolTip': 'Get Selection', 'checkExisting': False}
```
### Required:
 - **None**

### Optional:
 - **buttonLabel (str):** The Label for the command button.

 - **buttonToolTip (str):** A tool tip for the command button.

 - **checkExisting (bool):** If True, when reading values, (or pre-setting from the "text" or "save" setting) the tool will run a check to see if the node exists in your Maya scene.

 - **color (list):** RGB values for the widget.

 - **errorIfEmpty (bool):** If True, when reading the values for the widget, the tool will raise an error if empty.

 - **label (str):** Label for the widget.

 - **placeHolderText (str):**  Makes the line edit display a grayed-out placeholder text as long as the line edit is empty

 - **save (bool):** If True, the value set in the widget when the window is closed will be saved to preferences to be loaded as a default value the next time the tool opens.

 - **share (bool):** If True, the next widget will share a row with this widget.

 - **text (str):** Text to pre-fill in the line edit with a default value.

 - **toolTip (str):**  A short piece of text to remind the user of the widget's function when hovered over with the mouse.

<p>&nbsp;</p>

## pyNode (PyNode)(Maya Only)
A selection widget where the lineEdit is read-only, and it stores the single selection as a pymel PyNode

<img src="https://user-images.githubusercontent.com/32425349/74316765-06234d80-4d2f-11ea-9804-20c72317f113.png" alt="image" width="600"/>

###
```python
{'type': 'pyNode', 'label': 'PyNode:', 'toolTip': 'This is a tip', 'color': [10, 20, 30], 'share': False, 'save': False, 'text': '', 'placeholderText': 'Placeholder', 'errorIfEmpty': False, 'buttonLabel': ' > ', 'buttonToolTip': 'Get Selection', 'checkExisting': False}
```
### Required:
 - **None**

### Optional:
 - **buttonLabel (str):** The Label for the command button.

 - **buttonToolTip (str):** A tool tip for the command button.

 - **checkExisting (bool):** If True, when reading values, (or pre-setting from the "text" or "save" setting) the tool will run a check to see if the node exists in your Maya scene.

 - **color (list):** RGB values for the widget.

 - **errorIfEmpty (bool):** If True, when reading the values for the widget, the tool will raise an error if empty.

 - **label (str):** Label for the widget.

 - **placeHolderText (str):**  Makes the line edit display a grayed-out placeholder text as long as the line edit is empty

 - **save (bool):** If True, the value set in the widget when the window is closed will be saved to preferences to be loaded as a default value the next time the tool opens.

 - **share (bool):** If True, the next widget will share a row with this widget.

 - **text (str):** Text to pre-fill in the line edit with a default value.

 - **toolTip (str):**  A short piece of text to remind the user of the widget's function when hovered over with the mouse.

<p>&nbsp;</p>

## pyNodeMulti (list of PyNodes)(Maya Only)
A selectionMulti widget where the lineEdit is read-only, and it stores the multi-selection as a list of pymel PyNodes

<img src="https://user-images.githubusercontent.com/32425349/74316810-1dfad180-4d2f-11ea-9b07-143d5a7be7b6.png" alt="image" width="600"/>

###
```python
{'type': 'pyNodeMulti', 'label': 'PyNode Multi:', 'toolTip': 'This is a tip', 'color': [10, 20, 30], 'share': False, 'save': False, 'text': '', 'placeholderText': 'Placeholder', 'errorIfEmpty': False, 'buttonLabel': ' > ', 'buttonToolTip': 'Get Selection', 'checkExisting': False}
```
### Required:
 - **None**

### Optional:
 - **buttonLabel (str):** The Label for the command button.

 - **buttonToolTip (str):** A tool tip for the command button.

 - **checkExisting (bool):** If True, when reading values, (or pre-setting from the "text" or "save" setting) the tool will run a check to see if the node exists in your Maya scene.

 - **color (list):** RGB values for the widget.

 - **errorIfEmpty (bool):** If True, when reading the values for the widget, the tool will raise an error if empty.

 - **label (str):** Label for the widget.

 - **placeHolderText (str):**  Makes the line edit display a grayed-out placeholder text as long as the line edit is empty

 - **save (bool):** If True, the value set in the widget when the window is closed will be saved to preferences to be loaded as a default value the next time the tool opens.

 - **share (bool):** If True, the next widget will share a row with this widget.

 - **text (str):** Text to pre-fill in the line edit with a default value.

 - **toolTip (str):**  A short piece of text to remind the user of the widget's function when hovered over with the mouse.

<p>&nbsp;</p>

## intSpinner (int)
QSpinner for integer values

<img src="https://user-images.githubusercontent.com/32425349/74317640-a4fc7980-4d30-11ea-8a96-0bf7dc7d9aa0.png" alt="image" height="35"/>

###
```python
{'type': 'intSpinner', 'label': 'Int Spinner:', 'toolTip': 'This is a tip', 'color': [10, 20, 30], 'share': False, 'save': False, 'max': 99, 'min': 0, 'value': 0, 'step': 1}
```
### Required:
 - **None**

### Optional:
 - **color (list):** RGB values for the widget.

 - **label (str):** Label for the widget.

 - **max (int):** Maximum value for the spinner.

 - **min (int):** Minimum value for the spinner.

 - **save (bool):** If True, the value set in the widget when the window is closed will be saved to preferences to be loaded as a default value the next time the tool opens.

 - **share (bool):** If True, the next widget will share a row with this widget.

 - **step (int):** Increment by which to change the number value when the up or down button is pressed. Default is 1.

 - **toolTip (str):**  A short piece of text to remind the user of the widget's function when hovered over with the mouse.

 - **value (int):** Default Value for the spinner

<p>&nbsp;</p>

## floatSpinner  (float)
QSpinner for float values

<img src="https://user-images.githubusercontent.com/32425349/74317906-10dee200-4d31-11ea-8f60-0d1591866490.png" alt="image" height="35"/>

###
```python
{'type': 'floatSpinner', 'label': 'Float Spinner:', 'toolTip': 'This is a tip', 'color': [10, 20, 30], 'share': False, 'save': False, 'max': 99, 'min': 0, 'value': 0, 'step': 0.1}
```
### Required:
**None**

### Optional:
 - **color (list):** RGB values for the widget.

 - **label (str):** Label for the widget.

 - **max (float):** Maximum value for the spinner.

 - **min (float):** Minimum value for the spinner.

 - **save (bool):** If True, the value set in the widget when the window is closed will be saved to preferences to be loaded as a default value the next time the tool opens.

 - **share (bool):** If True, the next widget will share a row with this widget.

 - **step (float):** Increment by which to change the number value when the up or down button is pressed. Default is 1.

 - **toolTip (str):**  A short piece of text to remind the user of the widget's function when hovered over with the mouse.

 - **value (float):** Default Value for the spinner.

<p>&nbsp;</p>

## check (bool)
A checkbox

<img src="https://user-images.githubusercontent.com/32425349/74318153-8ba7fd00-4d31-11ea-89c8-9ea8908e40cd.png" alt="image" height="35"/>

###
```python
{'type': 'check', 'label': 'Check Box:', 'toolTip': 'This is a tip', 'color': [10, 20, 30], 'share': False, 'save': False, 'value': False}
```
### Required:
 - **None**

### Optional:
 - **color (list):** RGB values for the widget.

 - **label (str):** Label for the widget.

 - **save (bool):** If True, the value set in the widget when the window is closed will be saved to preferences to be loaded as a default value the next time the tool opens.

 - **share (bool):** If True, the next widget will share a row with this widget.

 - **toolTip (str):**  A short piece of text to remind the user of the widget's function when hovered over with the mouse.

 - **value (bool):** Default value for the checkbox.


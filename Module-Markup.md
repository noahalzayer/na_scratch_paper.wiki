#### Already know the tool and just jumping back here for reference on the input widgets? If so, you might want to check out Script Markup Quick-Reference in the Help menu. It has quick help topics and code snippets that copied in as templates when marking up a script.
<img src="https://user-images.githubusercontent.com/32425349/74122327-9753c200-4b7f-11ea-88f6-087412aa46b1.png" alt="image" width="200"/>

<p>&nbsp;</p>

# Jump To
- [Simple Tab Markup](#simple-tab-markup)
- [Advanced Tab Markup](#advanced-tab-markup)
- [Troubleshooting](#troubleshooting)

# Simple Tab Markup
If you simply have some functions that don't require input or special display, but just buttons to run, you can feed in a module that simply has defined functions and no special markup.

<img src="https://user-images.githubusercontent.com/32425349/74117074-328e6c80-4b6b-11ea-9a44-6132de1c56c1.png" alt="image" width="450"/>

The tool will simply create buttons for all of the callables/functions unless excluded either through the right-click menu (more on that in [Workflow Features](https://github.com/noahalzayer/na_scratch_paper/wiki/Startup:-Using-The-Tool#workflow-features)), or adding _scratch_exclude_ to the top of the function docstring

<img src="https://user-images.githubusercontent.com/32425349/74117153-8ef18c00-4b6b-11ea-87c8-ef7eabd90ab1.png" alt="image" width="450"/>

<p>&nbsp;</p>

# Advanced Tab Markup
### Jump To
- [Simple Buttons](#simple-buttons)
- [Frames](#frames)

If you want to edit the look of the window or add functions that require input of some sort, there are advanced tabs.

<img src="https://user-images.githubusercontent.com/32425349/74116496-a1b69180-4b68-11ea-9d2f-373fb64e0578.png" alt="image" width="450"/>

###

The function looks for a dictionary variable called _sp_instructions_.

```python
sp_instructions = {'contents': [],
                   'settings': {}} # Any overall settings should go here if you want
```

Functions get added to the window through _contents_ and _settings_ as suggested changes the settings of the window.

<p>&nbsp;</p>

These are the possible global settings for the tab:
```python
{
    'color': [100, 30, 30],  # Background Color
    'image': 'path/to/image.jpg',  # Background Image for the tab (Overrides Color)
    'toolTip': 'This tab does some cool stuff'
}
```


<p>&nbsp;</p>

You can then add frames or buttons in the _contents_ list. Though you can add whichever way you want, it's usually recommended that you append to the list before the functions for readability/editability
```python
sp_instructions['contents'].append({<FUNCTION CONTENTS>})
```

Functions can either be Simple Buttons or Frames with Inputs.
<p>&nbsp;</p>

### **Simple Buttons**

These are similar to simple tabs. Buttons that simply run a function with no input.
<img src="https://user-images.githubusercontent.com/32425349/74510472-bbcdd800-4eb8-11ea-9093-75fe2764d141.png" alt="image" width="450"/>


In their simplest form, you can simply add like this:

```python
sp_instructions['contents'].append({'simple': 'do_something_simple'})  # Simple value should be the function or string name of the function.
```
###

If you want simple, but with some flair, you can also add color, a custom label, an icon, or a tooltip to the dictionary
```python
{
    'simple': 'do_something_simple',
    'label': 'Button Label',
    'toolTip': 'Button tool tip',
    'color': [20, 40, 60],
    'icon': 'path/to/image.jpg'
}
```
<p>&nbsp;</p>

### **Frames**

Frames visually separate the functions and can take inputs to pass in to the functions.
<img src="https://user-images.githubusercontent.com/32425349/74510802-6219dd80-4eb9-11ea-981a-3d23ede574fc.png" alt="image" width="550"/>

To add frames, the code should look something like this:
```python
sp_instructions['contents'].append({'label': 'Do Something To a Node',
                                    'inputWidgets': [{'type': 'pyNode', 'label': 'Node: '}],
                                    'buttons': [{'label': 'Run from Field', 'function': 'do_something', 'inputs': [0], 'share': True},
                                                {'label': 'Run from Current Selection', 'function': 'do_something'}]})
```

###

##### Structure
Every frame requires a label, input widget(s) and command buttons.
```python
{
    'label': 'Frame Label',
    'inputWidgets': [],  # More on these later
    'buttons': [],

    # The rest of these are optional
    'color': [100, 20, 20],  # Background Color
    'image': os.path.join(IMG_DIR, 'clock.png'),  # Background Image (overrides color)
    'toolTip': 'Runs a cool functions'  # Tooltip for the frame
}
```
<p>&nbsp;</p>

Buttons should at least have a label, function and input indices
```python
'buttons': [
    {
        'label': 'Button',  # Button label
        'function': 'do_something',  # Function pointer (can either be the function or a string)
        'inputs': [0, 1, 2],  # Indices of the input widgets to read and pass in to the function as arguments

        # The rest of these are optional
        'share': False,  # If this is True, the next button will share a row with this button
        'toolTip': 'This is a Button.',  # The tooltip
        'icon': 'path/to/icon.png',  # The icon for the tooltip
        'color': [40, 40, 40]  # Color override for the button
    },
    # Any other buttons can go later in the list
]
```

###

For the _inputWidgets_, you'll need to add dicts for the widgets. The widgets have their own page with [more information.](https://github.com/noahalzayer/na_scratch_paper/wiki/Input-Class-Reference)

<p>&nbsp;</p>

# Troubleshooting

If something goes wrong when attempting to parse your script, it will display error information in the window as well as the script editor

<img src="https://user-images.githubusercontent.com/32425349/74116786-e7c02500-4b69-11ea-8508-97f752f9b161.png" alt="image" width="450"/>

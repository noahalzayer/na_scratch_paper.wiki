# Jump To
* [Installation](#installation)
* [Startup](#startup)
* [Use](#use)
* [Workflow Features](#workflow-features)

<p>&nbsp;</p>

# Installation
First, download the required files from the [releases](https://github.com/noahalzayer/na_scratch_paper/releases) page and unzip the folder.


### Maya
&nbsp;&nbsp;1. Drag maya_install.py in to the viewport in Maya

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://user-images.githubusercontent.com/32425349/74114912-7f6d4580-4b61-11ea-82c4-acb058d497eb.png" alt="image" width="500"/>


###
&nbsp;&nbsp;2. Fill out Shelf Button Preferences

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://user-images.githubusercontent.com/32425349/74114955-a9bf0300-4b61-11ea-8872-bf2ce80218e0.png" alt="image" width="250"/>


###
&nbsp;&nbsp;3. Click to Open The Tool

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://user-images.githubusercontent.com/32425349/74114807-14bc0a00-4b61-11ea-95fc-45a38aad826b.png" alt="image" width="600"/>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;


**What maya_install.py Does:**

It simply copies over the script files to the Maya internalVar user script directory and the images to the icons directory. It then brings up a dialog to auto-add a shelf button to call the tool with na_scratch_paper.run_maya()

### Others
For Vanilla Python or other programs with PySide2, add the files in the scripts directory to a directory in the Python Path

<p>&nbsp;</p>

# Startup
If you added the shelf button using the maya_install.py method, it should appear on your shelf.
<img src="https://user-images.githubusercontent.com/32425349/74114807-14bc0a00-4b61-11ea-95fc-45a38aad826b.png" alt="image" width="600"/>

###

If you messed up and pressed cancel, you can drag the install script again and it won't error. However, if you've edited the na_scratch_paper* python scripts, you'll need to make a separate copy beforehand as the script will overwrite the modules as part of the process.

If opting out, simply make a menu item, shelf button or some other method of calling with the following lines:

```python
import na_scratch_paper
na_scratch_paper.run_maya()
```
<p>&nbsp;</p>

# Use
So the tool's open, now what?

<img src="https://user-images.githubusercontent.com/32425349/74115709-4cc54c00-4b65-11ea-9aa8-950c6c51ddfd.png" alt="image" width="450"/>

###
As the text in the window indicates, you'll first need to add scripts.

<img src="https://user-images.githubusercontent.com/32425349/74115922-294ed100-4b66-11ea-8aa8-4b04a630c614.png" alt="image" width="150"/>

<img src="https://user-images.githubusercontent.com/32425349/74115994-6d41d600-4b66-11ea-9879-a539c31cf2ba.png" alt="image" width="450"/>

###
If you don't have a script ready or need inspiration, see the [examples](https://github.com/noahalzayer/na_scratch_paper/tree/master/examples) folder

<img src="https://user-images.githubusercontent.com/32425349/74115818-bc3b3b80-4b65-11ea-9fec-e3265228d75c.png" alt="image" width="450"/>

###
Once the script(s) are added and labeled and the dialog is saved, you should see tabs for each of the scripts
<img src="https://user-images.githubusercontent.com/32425349/74310113-3f54c100-4d21-11ea-92dd-5580c9444a29.png" alt="image" width="450"/>

&nbsp;
### Simple vs Advanced Tabs
**Simple**

If you simply have some functions that don't require input or special display, but just buttons to run, you can feed in a module that simply has defined functions and no special markup.

<img src="https://user-images.githubusercontent.com/32425349/74117074-328e6c80-4b6b-11ea-9a44-6132de1c56c1.png" alt="image" width="450"/>

The tool will simply create buttons for all of the callables unless excluded either through the right-click menu (more on that in [Workflow Features](#workflow-features)), or adding _scratch_exclude_ to the top of the function docstring

<img src="https://user-images.githubusercontent.com/32425349/74117153-8ef18c00-4b6b-11ea-87c8-ef7eabd90ab1.png" alt="image" width="450"/>

###
###

**Advanced**

For cases where inputs are desired for the script or decorative elements, adding a variable called sp_instructions to the script will instruct the tool on building a more custom UI.

<img src="https://user-images.githubusercontent.com/32425349/74116496-a1b69180-4b68-11ea-9d2f-373fb64e0578.png" alt="image" width="450"/>

For more information on creating and marking of scripts, see the [Module Markup Documentation Page](https://github.com/noahalzayer/na_scratch_paper/wiki/Module-Markup)

<p>&nbsp;</p>

# Workflow Features
### Refreshing
If you make edits to your script and wish to refresh the tab, while restarting the tool will re-read the module in a fresh way (no need to hack in some sort of reload() call,) you can also press the refresh button in the top-right corner or in the menu.

<img src="https://user-images.githubusercontent.com/32425349/74117714-68345500-4b6d-11ea-9c37-2f1f6a963313.png" alt="image" width="150"/>
<img src="https://user-images.githubusercontent.com/32425349/74117681-5488ee80-4b6d-11ea-9a92-9463b1702d3b.png" alt="image" width="40"/>

It will re-scan the script and rebuild the tab.

###
### Search
In the top search bar, you can filter out buttons or frames to find a tool

<img src="https://user-images.githubusercontent.com/32425349/74121008-88b6dc00-4b7a-11ea-8fe9-aaa68b7b79b5.png" alt="image" width="400"/>

You can do multiple keys separated by commas. If either of the keys, start with _not_, it will instead disqualify results. In the case of simple tabs, it will search the button text, and in the case of frames, the title label.

Note - Searching is not case sensitive.

###
### Right-Click
if you right-click in the body of the tabs, there are certain features available

<img src="https://user-images.githubusercontent.com/32425349/74121240-9ae54a00-4b7b-11ea-9f3e-c3fbba3689b5.png" alt="image" width="200"/>

###
**Global**

Refresh Tab - Refreshes the current tab's script and rebuilds.

Copy Script Path to Clipboard - Copies the path to the tab's source python script to the clipboard.

Open Script in Default Editor - Opens up the source script in whichever editor is set as the default editor for python files.

**Specific Cases**

If a button in a simple tab is right-clicked, a couple extra options come up:

<img src="https://user-images.githubusercontent.com/32425349/74121235-9456d280-4b7b-11ea-8457-fd7e1fd37ebb.png" alt="image" width="200"/>

###
Both should be fairly self-explanatory

Exclude Button - Adds the button to the exclude list so it won't be shown in the tab. To _un-exclude_ the button, right-click again, and there should be extra options to unhide it or all excluded buttons

<img src="https://user-images.githubusercontent.com/32425349/74121597-011e9c80-4b7d-11ea-9e51-f30c66df517f.png" alt="image" width="300"/>

###
Print Function Docstring - Prints the help docstring from the function if it exists.



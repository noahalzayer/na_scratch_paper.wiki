## [Installation](#installation)
First, download the required files from the [releases](https://github.com/noahalzayer/na_scratch_paper/releases) page and unzip the folder.

### Maya
1. Drag maya_install.py in to the viewport in Maya

<img src="https://user-images.githubusercontent.com/32425349/74114912-7f6d4580-4b61-11ea-82c4-acb058d497eb.png" alt="image" width="800"/>

###
###
2. Fill out Shelf Button Preferences

<img src="https://user-images.githubusercontent.com/32425349/74114955-a9bf0300-4b61-11ea-8872-bf2ce80218e0.png" alt="image" width="250"/>

###
###
3. Click to Open The Tool
<img src="https://user-images.githubusercontent.com/32425349/74114807-14bc0a00-4b61-11ea-95fc-45a38aad826b.png" alt="image" width="600"/>

###
###

**What maya_install.py Does:**

It simply copies over the script files to the Maya internalVar user script directory and the images to the icons directory. It then brings up a dialog to auto-add a shelf button to call the tool with na_scratch_paper.run_maya()

### Others
For Vanilla Python or other programs with PySide2, add the files in the scripts directory to a directory in the Python Path

## [Startup](#startup)
If you added the shelf button using the maya_install.py method, it should appear on your shelf.
<img src="https://user-images.githubusercontent.com/32425349/74114807-14bc0a00-4b61-11ea-95fc-45a38aad826b.png" alt="image" width="600"/>

If not, make a menu item, shelf button or some other method of calling with the following lines:

```python
import na_scratch_paper
na_scratch_paper.run_maya()
```
## [Use](#use)
So the tool's open, now what?

<img src="https://user-images.githubusercontent.com/32425349/74115709-4cc54c00-4b65-11ea-9aa8-950c6c51ddfd.png" alt="image" width="450"/>

As the text in the window indicates, you'll first need to add scripts.

<img src="https://user-images.githubusercontent.com/32425349/74115922-294ed100-4b66-11ea-8aa8-4b04a630c614.png" alt="image" width="150"/>


<img src="https://user-images.githubusercontent.com/32425349/74115994-6d41d600-4b66-11ea-9879-a539c31cf2ba.png" alt="image" width="450"/>

If you don't have a script ready or need inspiration, see the "examples" folder in the release zip

<img src="https://user-images.githubusercontent.com/32425349/74115818-bc3b3b80-4b65-11ea-9fec-e3265228d75c.png" alt="image" width="450"/>

Once the script(s) are added and labeled. Once saved, you should see tabs for each of the scripts

<img src="https://user-images.githubusercontent.com/32425349/74116496-a1b69180-4b68-11ea-9d2f-373fb64e0578.png" alt="image" width="450"/>

If something goes wrong when attempting to parse your script, it will display error information in the window as well as the script editor

<img src="https://user-images.githubusercontent.com/32425349/74116786-e7c02500-4b69-11ea-8508-97f752f9b161.png" alt="image" width="450"/>

For more information on creating and marking of scripts, see the [Module Markup Documentation](https://github.com/noahalzayer/na_scratch_paper/wiki/Module-Markup)


[JSON](https://en.wikipedia.org/wiki/JSON) is the format that Prairie uses for reading your Twine stories. To get your Twine story into Prairie, you'll have to export the story to JSON format.

In this tutorial, we'll show you
* how to install the JSON format in the Twine web interface
* how to use that format to export your data from the Twine web interface

## Installing the JSON format in Twine
In order to export your data to JSON, you need to add a JSON formatter to Twine. We'll use lazerwalker's [Twison](https://github.com/lazerwalker/twison) formatter. 

To add this format, go to your Twine web interface and click *Formats* in the right-hand sidebar. In the screen that pops up, select the *Add a New Format* tab and paste in `http://lazerwalker.com/twison/format.js`. Then, back in the *Story Formats* tab, click the Star button if you want to export to this format by default.


[![](https://fat.gfycat.com/ConfusedFoolhardyIvorybackedwoodswallow.gif)](https://gfycat.com/ConfusedFoolhardyIvorybackedwoodswallow)

## Exporting a Twine story to JSON
Open a Twine story you'd like to use in Prairie. Now, before moving forward, double check that this story is set to export in the JSON format! To do so, click the upward-pointing arrow to the right of the story name in the bottom bar. In the menu that pops up, select *Change Story Format*. Then ensure that *TwineJson* is selected as your story format.

![How to ensure that TwineJson is your story format](https://media.giphy.com/media/3o7TKUTL8AOWtXBcyI/giphy.gif)

Now, with this format selected for your story, simply press **Play.** This will open a new page that will allow you to download two files for your story. Make sure you tell your browser to *Allow* multiple downloads from the page (otherwise you will only download one of the two files).

![Dowloading the story as JSON](https://media.giphy.com/media/l0HlCeyED60tHwlri/giphy.gif)

## Important: Use the *plain* file!
The JSON export gave you two files: a *plain* file and a *hierarchical* file. The plain file has *plain* at the beginning of its filename and the hierarchical file has *hierarchical* at the beginning.

It is important that you use the **plain** file when importing your story into Prairie.


***

#### What next?
Click [here](https://github.com/mjavaly/Prairie/wiki/Importing-Twine-Data-into-Unity-with-Prairie) to read about importing your Twine story JSON file into Unity with Prairie!
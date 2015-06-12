# Prerequisites #
To use the latest CR\_Documentor, you must have...
  * Visual Studio 2012.
  * CodeRush 14.2 (2014.2.1) or higher.

CodeRush is a product from DevExpress that enhances Visual Studio and adds a nice plugin framework. While I recommend [getting the full version](https://www.devexpress.com/Products/CodeRush/), there is a free version called [CodeRush Xpress](http://www.devexpress.com/Products/Visual_Studio_Add-in/CodeRushX/).

# Installation #
Install the plugin automatically [via the Visual Studio Extension Gallery](http://visualstudiogallery.msdn.microsoft.com/668a65b5-2468-4afa-b78d-8c369850e2b2).

  * Inside Visual Studio, open the Extension Manager. (Tools -> Extension Manager...)
  * Search for `CR_Documentor`
  * Install the extension from the gallery.

or

  * Visit [the VS Gallery page for CR\_Documentor](http://visualstudiogallery.msdn.microsoft.com/668a65b5-2468-4afa-b78d-8c369850e2b2).
  * Click the "Download" button.

The [[Configuration Options]] page explains the various ways you can configure behavior.

**You may need to clear your CodeRush cache.** As of VS 2015 RC, you may notice that after installing the add-in, the _only add-in that shows up for CodeRush is CR_Doocumentor_. I'm not sure why this is, but it seems to be fixed by clearing out the files in your loader cache at `%appdata%\CodeRush for VS .NET\1.1\Settings.xml\Loader` and `%appdata%\CodeRush for VS .NET\1.1\Settings.xml\_Scheme_FrictionFree\Loader`. **It is safe to delete these files because they will be re-created on the next restart of VS.** This will get all the CodeRush features to show up again.

# Usage #

  * Open an instance of Visual Studio.
  * From the DevExpress menu, select "Tool Windows," then "Documentor."  This will show the Documentor window. (If you don't see the DevExpress menu, chances are you have CodeRush Xpress installed. See below for tips on usage with CodeRush Xpress.)
  * When working in a C# source file with XML documentation, watch the Documentor window as you edit your XML comments.  It will contain a preview of what your comments will look like when rendered into end-user documentation.

While viewing a source code file, CR\_Documentor provides an additional context menu.  Different options appear based on whether you are inside an XML doc comment or not; and whether you have text selected or not. These options help you while working with XML doc comments. See the [[Features]] page for information on what's available.

# Intranet Settings #
CR\_Documentor hosts a tiny web server to display your documentation preview. To display properly, you need to allow the script in that preview to run, which may mean you need to enable intranet settings in Internet Explorer. **If you get prompted to enable Intranet Settings, please do.**

# Toggle the Window via Keyboard #
If you'd rather show/hide the CR\_Documentor window using a keyboard shortcut, you can do that, too.

  1. Press `Ctrl+Shift+Alt+O` to open the CodeRush options menu.
  1. In the tree view on the left, expand the "IDE" node and select "Shortcuts."
  1. Click the small "A" button at the top of the options window to create a new keyboard shortcut.
  1. Press the key combination that you would like to use for displaying the CR\_Documentor window. For example, `Ctrl+Shift+Alt+D`
  1. In the "Command" dropdown, select "Toggle CR\_Documentor Window."
  1. Click "OK" to save the command and close the options window.

Now you can use the keyboard shortcut to show/hide the CR\_Documentor window rather than the DevExpress "Tool Windows" menu.

# CodeRush Xpress #
By default the free CodeRush Xpress does not display the DevExpress menu in Visual Studio. There are [instructions on getting this menu to appear](http://stackoverflow.com/questions/2878437/how-to-display-coderush-menu-item-in-vs) though it may be simpler to assign a keyboard shortcut to toggle the CR\_Documentor window. Use the instructions above to set up a keyboard shortcut.
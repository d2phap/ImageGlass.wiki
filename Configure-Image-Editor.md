### ImageGlass supports using your image editor of choice. 

1. Open the Settings dialog (Main menu -> Settings)
1. In the Settings dialog, select the 'Edit' tab from the list on the left.
1. In the list of file extensions (labelled 'Select application for image editing'), select the extension for which you want to set an editor.
1. Click on the 'Edit' button below the list.

![edit image settings selection screen snap](https://github.com/d2phap/ImageGlass/raw/master/Wiki/ig_set_edit1.png)

You will now see the image editor configuration dialog:

![edit image settings dialog screen snap](https://github.com/d2phap/ImageGlass/raw/master/Wiki/ig_set_edit2.png)

In the above screenshot, Adobe Photoshop CS is being configured as the editor for JPEG images.
1. For the "App path" you must find the executable to invoke the image editor.
1. For the "App arguments", specify any command line arguments as required by the editor. The `<file>` string represents the path to the image. 
1. Most applications will require double-quotes around the `<file>` string to deal with spaces in the file path. The known exceptions are applications such as Windows Photo Viewer (see below).

### Configuring Windows Photo Viewer as the Image Editor

The following settings are required to support the Windows Photo Viewer as the image "editor":

**App path:** `C:\Windows\System32\rundll32.exe`

**App arguments:** `"C:\Program Files\Windows Photo Viewer\PhotoViewer.dll",ImageView_Fullscreen <file>`


This is a thread captured from the Google group. A placeholder for future update and improvement. Lightly edited for brevity.

When installing on multiple user computers, there are a couple of details related to the initial configuration, and user settings, which might be useful to keep in mind.

### Original post:
> We are trying to deploy using Landesk.
Trying to deploy to Win10 64bit 1709 (build 16299.309)

>We Install with the silent switch.
We xcopy the igconfig file to \Program Files\ImageGlass

>This igconfig file has been copied from another computer that has already run the First Launch wizard.
>...
>When we go to launch Image Glass it still wants us to go through the wizard.
We can click Skip and it opens to a blank page.
We then close the program and re-open and it works as it should.
We are a community college and some of our students might not understand opening and then closing and re-opening...

### My reply:
The `igconfig.xml` file is used when ImageGlass determines it is running in "portable mode". This determination is _solely_ based on whether the user has the privileges to _write_ to the IG installation folder.

Since the wizard is being invoked, it most likely means the user account does not. IG will then be looking for configuration settings in the Registry, not finding any, and invoke the wizard. [Using 'skip' then establishes default settings.]

You can verify this by running IG on a User machine, and then look in the registry for the folder `HKEY_CURRENT_USER\SOFTWARE\PhapSoftware\ImageGlass`; if that exists, IG is not using `igconfig.xml`.

You can:
1. Insure that `\program files\ImageGlass`, has Write (and probably Modify) access enabled for the Users group. If being under `\program files` causes issues, you might consider installing to a different location.
2. Clone the ImageGlass registry folder as part of the install process, bypassing `igconfig.xml`. Insure the key `HKEY_CURRENT_USER\SOFTWARE\PhapSoftware\ImageGlass\FirstLaunchVersion` has the value 5.



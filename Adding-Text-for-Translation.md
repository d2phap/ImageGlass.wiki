ImageGlass is translated to multiple languages when released. So when a new GUI element is added, any user-visible text must be added correctly to support translation. User-visible text includes the text on the control as well as tooltip text.

New text must:
1. Be added to Language.cs `Source/Components/ImageGlass.Library/Language/Language.cs` 
2. Set as the control's `Text` value in the appropriate location.

Best illustrated with an example. A new menu entry is being added to the application main menu:
1. New control `mnuMainExitApplication` is created and added to frmMain.

2. The user-visible text is added to Language.cs, nearby to other related strings:
```
Items.Add("frmMain.mnuMainExitApplication", "Exit ImageGlass"); //v6.1
```
Note how the name includes the name of the control (mnuMainExitApplication) as well as the container (frmMain). Also note the comment indicating which release of ImageGlass the string will appear in.

3. The control's Text is set in `frmMain_Activated`:
```
mnuMainExitApplication.Text = GlobalSetting.LangPack.Items["frmMain.mnuMainExitApplication"];
```
Depending on the form, the appropriate location might be called `InitLanguagePack`.


Do not use a separate file as a partial class to extend any existing class.

E.g. do not extend the frmSetting class by creating a separate file (e.g. "frmSetting2.cs") and modifying the two class instances to "partial class frmSetting".

All functionality for a given class should be in a single .cs file.

The .Designer.cs and .resx files are exceptions!
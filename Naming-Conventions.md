Some naming conventions which should be used:

### Use prefix `Is` or `Has` for `bool` entities.

This applies to properties, settings, variables and arguments.

`public static bool IsStartUpDirWritable { get; set; } = true;`

### Use camel case for argument names.

```
private void ApplyZoomMode(ZoomMode zoomMode, bool isResetScrollPosition = true)
{
}
```

### Provide a `<summary` description for all properties: reason and purpose.

Especially settings properties.
```
/// <summary>
/// Check if frmColorPicker is opening.
/// This is for toggle Color Picker menu in frmMain
/// </summary>
public static bool IsColorPickerToolOpening { get; set; } = false;
```

### Use intelligent names.

E.g. don't use `path`, use `folderPath` or `filePath` as appropriate.

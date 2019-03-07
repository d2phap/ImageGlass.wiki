- Indentation is with tabs, tabs set to 4 spaces.
- Braces are Allman style : each on separate lines, block contents indented, required even if one line enclosed.
- two blank lines after a function
- when using #region (which is highly encouraged), align with the code

Sample:
```
    #region Foobar
    private void function()
    {
        if (foo())
        {
            do something;
        }

    }


    #endregion
```

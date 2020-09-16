# CitaviAddOnEx Wiki

Here you will find some extra informations about the extended CitaviAddOn model.

## Fluent methods

In some cases it will be usefull if the citavi addon model works a little bit more fluent. For that case the `Commandbar` and `CommandbarMenu` get now support for a more fluent syntax in using the `CreateCommandbarMenu()`, `CreateCommandbarButton()`, `UpdateCommandbarMenu()` and `UpdateCommandbarButton()` extensions methods. Here are some examples for using.

```csharp
public void OnHostingFormLoaded (MainForm mainForm)
{
    mainForm
        .GetMainCommandbarManager ()
        .GetReferenceEditorCommandbar (MainFormReferenceEditorCommandbarId.Menu)
        .CreateCommandbarMenu ("C807F676-C51F-426C-939B-1B4DC2466F06", "Menu 1", (menu) =>
        {
            menu.DropDownArrowStyle = DropDownArrowStyle.Default;
            menu.Image = null;
            menu.CreateCommandbarButton ("C807F676-C51F-426C-939B-1B4DC2466F07", "Button 1.1", (button) =>
            {
                button.HasSeparator = true;
                button.Shortcut = Shortcut.CtrlA;
            });
            menu.CreateCommandbarButton ("C807F676-C51F-426C-939B-1B4DC2466F08", "Button 1.2", (button) =>
            {
                button.HasSeparator = false;
            });
        })
        .CreateCommandbarMenu ("C807F676-C51F-426C-939B-1B4DC2466F09", "Menu 2", (menu) =>
        {
            menu.DropDownArrowStyle = DropDownArrowStyle.Default;
            menu.Image = null;
            menu.CreateCommandbarButton ("C807F676-C51F-426C-939B-1B4DC2466F10", "Button 2.1", (button) =>
            {
                button.HasSeparator = true;
                button.Shortcut = Shortcut.CtrlA;
            });
            menu.CreateCommandbarButton ("C807F676-C51F-426C-939B-1B4DC2466F11", "Button 2.2", (button) => 
            {
                button.HasSeparator = false;
            });
        });
}
```

```csharp
public override void OnLocalizing (MainForm mainForm) 
{
    mainForm
        .GetMainCommandbarManager ()
        .GetReferenceEditorCommandbar (MainFormReferenceEditorCommandbarId.Menu)
        .UpdateCommandbarMenu ("C807F676-C51F-426C-939B-1B4DC2466F05", (menu) => 
        {
            menu.Text = "Menu 1 (neu)";
            menu.UpdateCommandbarButton ("C807F676-C51F-426C-939B-1B4DC2466F06", (button) => button.Text = "Button 1.1 (neu)");
            menu.UpdateCommandbarButton ("C807F676-C51F-426C-939B-1B4DC2466F07", (button) => button.Text = "Button 1.2 (neu)");
        })
        .UpdateCommandbarMenu ("C807F676-C51F-426C-939B-1B4DC2466F10", (menu) => 
        {
            menu.Text = "Menu 2 (neu)";
            menu.UpdateCommandbarButton ("C807F676-C51F-426C-939B-1B4DC2466F08", (button) => button.Text = "Button 2.1 (neu)");
            menu.UpdateCommandbarButton ("C807F676-C51F-426C-939B-1B4DC2466F09", (button) => button.Text = "Button 2.2 (neu)");
        });
}
```

The idea advantage is that the current scope is easilier visible.


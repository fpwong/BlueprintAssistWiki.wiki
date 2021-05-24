### Navigate to the plugin settings and click the `Set as Default` button. Follow the prompts that pop-up

![](https://i.imgur.com/6U94F31.jpg)

### The plugin settings will be saved to the file
* `{Project Folder}/Config/DefaultEditorPerProjectUserSettings.ini`

![](https://i.imgur.com/IPXN7EC.jpg)

* Add the file to source control (it may already have been added if you have source control enabled in UE4)
* If you wish to edit the settings as plain text, see the Blueprint Assist section. It will look like this:

```
[/Script/BlueprintAssist.BASettings]
bAddToolbarWidget=True
PinHighlightColor=(R=0.200000,G=0.200000,B=0.200000,A=1.000000)
PinTextHighlightColor=(R=0.728000,G=0.364000,B=0.003000,A=1.000000)
...
```
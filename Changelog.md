### 3.0.0 (WIP)

* Added setting expand 
* Added open window menu, open *most* editor windows: `Ctrl+Shift+K` (this replaces the open setting menu)
* Added tab switcher menu: `Shift+Tab` (replaces open setting menu)
* Added feature: generate getter / setter context menu for variable nodes https://github.com/fpwong/BlueprintAssistWiki/issues/22 (TODO: Link documentation)
* Added auto-set variable defaults, see New Variable Defaults section in the settings (TODO: Link documentation)
* Added behavior: automatically update `Instance Editable` when you set `Expose on Spawn` to true on a variable
* Added behavior: automatically generate parent event call when possible
* Added live coding compile successful sound (disabled by default)
* Added invisible knot nodes (disabled by default)
* Added command rename selected node: `F2` on a selected variable or macro to rename it
* Removed create variable menu
* Improvements to formatting
* Fix issue with sharing settings through source control: https://github.com/fpwong/BlueprintAssistWiki/wiki/Sharing-plugin-settings-per-project
* Fix compile issues with UE5
* Fixed issue with creating knot nodes: https://github.com/fpwong/BlueprintAssistWiki/issues/32
* Fixed issue with select variable menu: https://github.com/fpwong/BlueprintAssistWiki/issues/28
* Fixed issue with create symbol menu: https://github.com/fpwong/BlueprintAssistWiki/issues/27
* Fixed issue with undo not working correctly on comments: https://github.com/fpwong/BlueprintAssistWiki/issues/23
* Fixed issue with undo not working correctly when running format all on unlinked event nodes
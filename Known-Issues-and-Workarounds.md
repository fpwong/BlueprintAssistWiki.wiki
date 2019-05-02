## Formatting has odd spacing
This is quite a common issue. The node size is calculated and saved when you open the graph (or before formatting). So if the size of a node ever changes, the formatting algorithm will use the old size. You can fix this by selecting the node and pressing the RecalculateNodeSize hotkey ( *CTRL + SHIFT + R* ).

![](https://i.imgur.com/swDgaxQ.jpg)

## Hotkeys stop working
(this should not happen anymore! - please tell me if this is happening to you) If the plugin hotkeys stop working you can try refreshing the graph (compile + save). If that doesn't fix it, reopening the blueprint should fix the issue.

TODO
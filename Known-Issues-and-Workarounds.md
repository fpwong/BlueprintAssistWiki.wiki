## Formatting has odd spacing
This is quite a common issue. The node size is calculated and saved when you open the graph (or before formatting). So if the size of a node ever changes, the formatting algorithm will use the old size. You can fix this by selecting the node and pressing the RecalculateNodeSize hotkey ( *CTRL + SHIFT + R* ).

![](https://i.imgur.com/swDgaxQ.jpg)

## Undo is not working
If undo stops working, go to the main UE4 tab (the one with your map) and click *Save Current*. This will clear the undo history. Please report this to the forums or issues page here in the wiki!
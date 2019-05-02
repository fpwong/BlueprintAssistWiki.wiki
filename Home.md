Welcome to the BlueprintAssist wiki!
# Features

### Node creation

* Node formatting - ( *F* )
   * Blueprints
![](https://i.imgur.com/RweXyxv.gif)
   * Behavior Tree
![](https://i.imgur.com/KYE8Sl5.gif)
   * ~~Material graph~~ (not supported yet)
   * ~~Sound cue graph~~ (not supported yet)
   * ~~Niagara~~ (not supported yet)


* Node creation menu ( *TAB* )
* Pin-linker menu ( *CTRL + L* )

***
### Navigating the graph

* Pin selection ( *Arrow Keys* ) and editing ( *CTRL + E* )
* Break pin link ( *CTRL + K* )

![](https://i.imgur.com/nWEYjGq.gif)

* Go-to-symbol menu ( *CTRL + G* )

![](https://i.imgur.com/O201yCf.png)



* Duplicate node for each link ( *CTRL + SHIFT + D* )

![](https://i.imgur.com/Ttm6kVR.gif)

* Smart delete ( *SHIFT + Delete* )

![](https://i.imgur.com/Am3DkTn.gif)

* Select node in direction ( *CTRL + Arrow Keys* )
* Shift camera in direction ( *CTRL + Arrow Keys* )
* Go To (Previous | Next) Selection History  ( *ALT + Left | ALT + Right* )
* Swap node ( *CTRL + Comma , | CTRL + Period .* )
* Toggle context sensitive for blueprint creation menu ( *CTRL + T* )
* Get context menu for pin / for node

# Important information

## Node size
When you query the size of a node, the value UE4 returns depends on the zoom level. It is not possible to access base size of the node without accessing some private variables / functions. To workaround this, when a graph is opened the plugin moves to every node at maximum zoom level and captures the size of the node. In a very large graph this may take up to a minute.

Hence you may find that the format function may cause some nodes to have bad spacing. This is most likely since the size of the node has changed. Example image below. To fix this select the nodes which look bad and press ( *CTRL + SHIFT + R* ) to recalculate the size of the node.

![](https://i.imgur.com/swDgaxQ.jpg)
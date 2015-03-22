The relationship between a folder containting files and additional folders is reasonably implemented with help of the [compsite pattern](Composite pattern). The following classes represent the roles of the pattern in our implementation:

* _Component_: FileComponent (interface)
* _Leaf_: FileLeaf
* _Composite_: FolderComposite

Common attributes and methods have been merged into an abstract base class `AbstractFileComponent` as shown in the figure below.

![](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/FileComposite_simple.png)
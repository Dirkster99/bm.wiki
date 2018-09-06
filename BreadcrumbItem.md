- [BreadcrumbTreeItem.xaml](../blob/master/BmLib/Controls/Breadcrumbs/BreadcrumbTreeItem.xaml)/[BreadcrumbTreeItem.xaml.cs](../blob/master/BmLib/Controls/Breadcrumbs/BreadcrumbTreeItem.xaml.cs)

A *BreadcrumbTreeItem* control is one item that is displayed with in a [BreadcrumbTree](BreadcrumbTree). The content of a BreadcrumbTreeItem can be any other control (just like with <a href="https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.treeviewitem">TreeViewItem</a>).

# Parts
- **PART_Header** (FrameworkElement, inherited from <a href="https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.treeviewitem">TreeViewItem</a>)
- **ItemsHost** (ItemsPresenter, inherited from <a href="https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.treeviewitem">TreeViewItem</a>)

# Dependency Properties

| Name (Type)                             | Description   |
| --------------------------------------- | ------------- |
| IsOverflowed(bool)                      |               |
|                                         |               |
| SelectedChild (object)                  |               |
|                                         |               |
| ValuePath (string)                      |               |
|                                         |               |
| IsChildSelected (bool)                  |               |
|                                         |               |
| IsCurrentSelected (bool)                |               |
|                                         |               |
| IsCaptionVisible (bool)                 |               |
|                                         |               |
| MenuItemTemplate                        |               |
|                                         |               |
| OverflowItemCount                       |               |
|                                         |               |

# Screenshot
![](https://raw.githubusercontent.com/Dirkster99/Docu/master/bm/BreadcrumbTreeItem_PART_CAPTIONBUTTON_PART_Toggle.png)